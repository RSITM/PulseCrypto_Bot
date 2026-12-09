# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8422
First observation: 2026-11-10T00:01:21.165000+00:00
Latest observation: 2026-12-09T07:56:30.746000+00:00
5-minute slots captured: 8422 of 8448 expected (99.69% coverage); missing: 26
Trigger sources: schedule=30, workflow_dispatch=8392

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8422 | 8412 | 9 | 8421 | 0 | 0 | 0 | 0.4058 |
| ETHUSDT | 8422 | 8413 | 9 | 8422 | 0 | 0 | 0 | 0.7306 |
| SOLUSDT | 8422 | 8413 | 9 | 8422 | 0 | 1 | 1 | 2.0708 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
