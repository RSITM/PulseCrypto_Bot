# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8430
First observation: 2026-11-06T00:01:21.051000+00:00
Latest observation: 2026-12-05T08:46:32.922000+00:00
5-minute slots captured: 8430 of 8458 expected (99.67% coverage); missing: 28
Trigger sources: schedule=34, workflow_dispatch=8396

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8430 | 8422 | 7 | 8429 | 0 | 0 | 0 | 0.2559 |
| ETHUSDT | 8430 | 8423 | 7 | 8430 | 0 | 0 | 0 | 0.6114 |
| SOLUSDT | 8430 | 8423 | 7 | 8430 | 0 | 1 | 1 | 1.9615 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
