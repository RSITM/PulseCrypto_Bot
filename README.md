# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8325
First observation: 2026-12-04T00:01:27.678000+00:00
Latest observation: 2027-01-02T00:31:24.859000+00:00
5-minute slots captured: 8325 of 8359 expected (99.59% coverage); missing: 34
Trigger sources: schedule=28, workflow_dispatch=8297

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8325 | 8316 | 9 | 8325 | 0 | 1 | 0 | 0.6253 |
| ETHUSDT | 8325 | 8316 | 9 | 8325 | 0 | 2 | 2 | 0.9979 |
| SOLUSDT | 8325 | 8316 | 9 | 8325 | 0 | 1 | 1 | 2.1401 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
