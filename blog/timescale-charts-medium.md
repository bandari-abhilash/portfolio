# Fast Charts, Slow Lessons: Running TimescaleDB Behind a Market-Data API

*Picking a database for candles, the hurdles that only show up in production, and what it takes to keep a chart request in single-digit milliseconds.*

A trading chart looks simple. You pick a symbol, pick an interval, and candles appear. Behind it is a question the database has to answer thousands of times a minute: *give me the open, high, low, close and volume for this instrument, in buckets of this size, over this range, right now.* The instrument could be any of tens of thousands across NSE, BSE, MCX and NCDEX. The range could be the last hour or the last six years. The interval could be five seconds or a month. Users want all of them instantly, and preferably during market hours, which is also when everything else is busy.

This post covers how we serve that with TimescaleDB: why we picked it, how the pieces fit, the problems that only appeared under real load and real history, and how moving the database onto Kubernetes with our DevOps team went. The headline number is the API answering uncached chart requests in a median of **about 5 ms**. The more interesting part is everything that tried to make it 5 seconds.

## Why TimescaleDB for charts

A chart service is mostly a time-series problem with a very predictable access pattern: one instrument, one bucket size, one time range. Raw ticks arrive all day; candles are read all day. We wanted a database that would do most of the aggregation work before the request arrived.

InfluxDB was the first thing we tried, because it's the obvious time-series choice. Two things ruled it out. The first was cost: the managed offering on AWS was very expensive for our data volume. InfluxDB 3 looked better on paper, since it can keep data as files in S3, but the capabilities we needed came with a commercial license, and that was expensive too. The second was more fundamental. With InfluxDB, our service would have had to compute and maintain the candle aggregates itself. TimescaleDB does that in the database, so the API never has to. We didn't evaluate ClickHouse. This was a decision, not a bake-off.

What TimescaleDB gave us:

- **It's Postgres.** Standard SQL, the Go driver we already used (`pgx`), the same tooling, backups and `EXPLAIN` we already knew. Our instrument reference data already lived in Postgres, so the team didn't need to learn a new query language before shipping a chart.

- **Continuous aggregates.** Candles are a `GROUP BY` over time buckets. TimescaleDB can keep that result materialized and refresh it incrementally as ticks arrive, so a request reads finished candles instead of aggregating raw ticks.

- **Hypertables and compression.** Data is split into time chunks automatically. Old chunks compress very well and are rarely rewritten, which suits market history exactly: yesterday's ticks never change (in theory, more on that later).

- **`time_bucket()` at query time.** Any interval we don't materialize can still be built on the fly from a finer one.

That last point became an important design decision. It's tempting to materialize every interval the chart offers. We started that way, with a ladder of continuous aggregates from five seconds to a month. Eventually eight of them turned out to be never read: intervals like 2, 4, 10 and 30 minutes, or 1 to 4 hours, are cheaper to compute at request time from the 1-minute aggregate than to keep refreshing in the background. Those eight aggregates added up to hundreds of gigabytes of carefully maintained candles that nobody looked at. A correct system now has exactly ten.

## How the pieces fit

![Ticks flow from the live feed handler and the backfill batch into TimescaleDB, through continuous aggregates, to the Go charts API.](https://bandariabhilash.com/blog/assets/timescale-chart-flow.png)

*Ticks go in on the left; candles come out on the right. Adjustment for splits and bonuses happens at the very end, so nothing upstream ever has to be rewritten for one.*

Ticks reach the database from two places. A Go feed handler writes live exchange broadcasts during the day. A separate batch job loads historical ticks with `COPY`, which is how the archive reaches back to 2020. The continuous aggregates turn ticks into candles, and the API, also in Go, turns candles into responses.

## Getting a chart request into single digits

No single trick got the API to a few milliseconds. Several design choices each removed one kind of work from the request path.

### Read finished candles, not ticks

Every common interval is served directly from a continuous aggregate, using an index that leads with the instrument and then the bucket. A typical request becomes “one instrument, a contiguous bucket range”, which Postgres answers with a short index range scan. The less common intervals use `time_bucket()` over the 1-minute aggregate, so even those never touch raw ticks.

### Cache what doesn't change, and remember how much you cached

Historical candles don't change, so Redis keeps them. A plain get-or-set cache breaks as soon as a user scrolls the chart one week further back. Each cached series therefore stores a *coverage range* next to the candles. When a request extends past it, the API fetches only the missing gap on the left or right, in parallel, and merges the result. Today's intraday candles take a separate path straight to the database, because they're still changing. A third path handles requests that span both.

### Adjust for corporate actions at the very end

When a stock splits or issues bonus shares, every historical price before the ex-date has to be scaled, or the chart shows a cliff that never happened. With backward adjustment the anchor moves, so every new corporate action reprices all earlier history. Materializing adjusted prices would mean rewriting aggregates and flushing caches every time a company announced a bonus.

So we never store adjusted prices. Raw ticks, the aggregates and Redis all hold raw values. A daily batch computes a per-instrument step function of cumulative factors. The API loads it into memory once a day and multiplies candles as the last step before responding. That costs about **1 µs per 1,000 candles** when an instrument has corporate actions and a few nanoseconds when it doesn't. A new split becomes a non-event: nothing is invalidated, and the map simply reloads in the morning.




## Moving to EKS, with the DevOps team

The database started on a single, well-tuned EC2 instance. That was fine for speed and risky for availability: one host meant one failure domain. Our DevOps team moved TimescaleDB onto an EKS cluster built for **99.99% availability** and migrated the data. They also took the chance to upgrade from Postgres 14 with TimescaleDB 2.15 to Postgres 17 with TimescaleDB 2.29. They owned the cluster, storage and the migration itself. We owned verifying that the charts still came out right and still came out fast.


### The 90× slowdown that wasn't the hardware

The first load tests on the new cluster were bad. Some interval and range combinations ran **25–90× slower** than on the old host. Before we found the real cause, DevOps raised the volume to 24k IOPS and 1,000 MB/s and tuned shared memory and buffer settings. That was worth doing: it removed a fixed per-query cost and trimmed the tail by 15–20%. But it didn't change the query plan, and the plan was the problem.

`EXPLAIN (ANALYZE, BUFFERS)` on the same query told the story. The planner estimated *one row* for a scan that matched about ten million. It chose a low-selectivity index and read **33 million rows to return 7,500**. The cause was stale statistics. The restored database had almost never been analyzed: fewer than one chunk in four hundred had ever been touched by autoanalyze, most likely because TimescaleDB disables autovacuum on compressed chunks. A single `ANALYZE` fixed it.

*Same query, same data, uncached*

|  | EKS, stale stats | EKS, after ANALYZE |
|---|---|---|
| Execution time | 4,023 ms | 501 ms |
| Buffers touched | 430,159 | 10,509 |
| Index chosen | segment + bucket | instrument + bucket |

End to end, with the cache disabled and the API under steady load:

*Charts API latency, uncached, before and after the fix*

| Metric | Before | After |
|---|---|---|
| p50, all requests | 75 ms | **5 ms** |
| p50, 1-hour candles | 728 ms | **6 ms** |
| p50, 4-hour candles | 2,939 ms | **8 ms** |
| p90 | 961 ms | 68 ms |
| p99 | 4,642 ms | 344 ms |



Kubernetes also brought one small difference of its own. Containers get a 64 MiB `/dev/shm` by default, where a regular host gives half its RAM. Parallel query workers allocate shared memory there, and when it runs out they fail with `could not resize shared memory segment`. A memory-backed `emptyDir` mounted at `/dev/shm` fixes it.


TimescaleDB has been a good fit for charts. It's Postgres underneath, so every problem above could be diagnosed with tools we already knew. Every problem above was also one we created by trusting a default. The database is fast; keeping it fast is the actual job.

Thanks to our DevOps team for the EKS cluster, the migration, and patiently running every SQL script I sent their way, including the ones that were mostly comments.


