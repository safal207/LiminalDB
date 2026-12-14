# LiminalDB: durable agent storage and ledger replay

Local Rust evidence ledger with a write-ahead log, snapshots, and replayable projections.

## When to choose LiminalDB

Choose it when a local restart must preserve action authorization, observed results and evidence of state transitions.

## Input

A local artifact directory plus synthetic actions, approval records and outcomes in the example.

## Expected output

The reviewer example reopens the local ledger, asserts that the recovered projection equals the previously recorded projection, then prints a durable event count and the projection.

## Limits

Pre-1.0. No claim of production hardening, independent security audit or replication. Do not infer agent authorization or workflow success from storage replay alone.

## Local recovery check

Requires Rust. Synthetic data only.

```sh
git clone https://github.com/safal207/LiminalDB.git
cd LiminalDB
git checkout 61b02fc81e0cb5cf1f1ed4658ecff58f683cb728
cargo run -q --locked -p liminal-store --example trustworthy_transition_ledger
```

[Exact source](https://github.com/safal207/LiminalDB/blob/61b02fc81e0cb5cf1f1ed4658ecff58f683cb728/liminal-db/crates/liminal-store/examples/trustworthy_transition_ledger.rs) · [Published test run](https://github.com/safal207/LiminalDB/actions/runs/31789522250)
