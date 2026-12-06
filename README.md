# tcp-timestamps-rollover-validator

验证 TCP timestamp rollover、PAWS 判定和连接恢复状态。

## Scope

The task consumes offline packet and connection events. It does not capture live
traffic or modify the host network stack.

## Expected Deliverable

Provide deterministic Node.js 24.16.0 analysis for timestamp validity, packet
ordering, and connection recovery. Tests use `node:test` and run with
`node --test`.
