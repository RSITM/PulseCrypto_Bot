# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8425
First observation: 2026-11-06T00:01:21.051000+00:00
Latest observation: 2026-12-05T08:21:31.729000+00:00
5-minute slots captured: 8425 of 8453 expected (99.67% coverage); missing: 28
Trigger sources: schedule=34, workflow_dispatch=8391

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8425 | 8417 | 7 | 8424 | 0 | 0 | 0 | 0.2554 |
| ETHUSDT | 8425 | 8418 | 7 | 8425 | 0 | 0 | 0 | 0.6113 |
| SOLUSDT | 8425 | 8418 | 7 | 8425 | 0 | 1 | 1 | 1.9614 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
