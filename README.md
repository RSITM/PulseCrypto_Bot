# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8441
First observation: 2026-11-05T00:01:39.743000+00:00
Latest observation: 2026-12-04T10:01:22.679000+00:00
5-minute slots captured: 8441 of 8473 expected (99.62% coverage); missing: 32
Trigger sources: schedule=34, workflow_dispatch=8407

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8441 | 8432 | 8 | 8440 | 0 | 0 | 0 | 0.1522 |
| ETHUSDT | 8441 | 8433 | 8 | 8441 | 0 | 0 | 0 | 0.5572 |
| SOLUSDT | 8441 | 8433 | 8 | 8441 | 0 | 1 | 1 | 1.8731 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
