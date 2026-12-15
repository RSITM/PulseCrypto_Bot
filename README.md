# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8590
First observation: 2026-11-16T00:01:28.270000+00:00
Latest observation: 2026-12-15T21:36:38.993000+00:00
5-minute slots captured: 8590 of 8612 expected (99.74% coverage); missing: 22
Trigger sources: schedule=25, workflow_dispatch=8565

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8590 | 8583 | 6 | 8589 | 0 | 0 | 0 | 0.5001 |
| ETHUSDT | 8590 | 8584 | 6 | 8590 | 0 | 0 | 0 | 0.8339 |
| SOLUSDT | 8590 | 8584 | 6 | 8590 | 0 | 1 | 1 | 2.1448 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
