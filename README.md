# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8590
First observation: 2026-11-25T00:01:24.784000+00:00
Latest observation: 2026-12-24T22:11:39.977000+00:00
5-minute slots captured: 8590 of 8619 expected (99.66% coverage); missing: 29
Trigger sources: schedule=29, workflow_dispatch=8561

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8590 | 8582 | 7 | 8589 | 0 | 0 | 0 | 0.6249 |
| ETHUSDT | 8590 | 8583 | 7 | 8590 | 0 | 2 | 1 | 0.9756 |
| SOLUSDT | 8590 | 8583 | 7 | 8590 | 0 | 2 | 2 | 2.1487 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
