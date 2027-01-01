# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8506
First observation: 2026-12-03T00:01:34.216000+00:00
Latest observation: 2027-01-01T15:36:22.699000+00:00
5-minute slots captured: 8506 of 8540 expected (99.6% coverage); missing: 34
Trigger sources: schedule=27, workflow_dispatch=8479

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8506 | 8497 | 9 | 8506 | 0 | 1 | 0 | 0.6558 |
| ETHUSDT | 8506 | 8497 | 9 | 8506 | 0 | 2 | 2 | 1.0042 |
| SOLUSDT | 8506 | 8497 | 9 | 8506 | 0 | 1 | 1 | 2.1489 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
