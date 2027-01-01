# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8567
First observation: 2026-12-03T00:01:34.216000+00:00
Latest observation: 2027-01-01T20:41:26.422000+00:00
5-minute slots captured: 8567 of 8601 expected (99.6% coverage); missing: 34
Trigger sources: schedule=28, workflow_dispatch=8539

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8567 | 8558 | 9 | 8567 | 0 | 1 | 0 | 0.6518 |
| ETHUSDT | 8567 | 8558 | 9 | 8567 | 0 | 2 | 2 | 1.0016 |
| SOLUSDT | 8567 | 8558 | 9 | 8567 | 0 | 1 | 1 | 2.1493 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
