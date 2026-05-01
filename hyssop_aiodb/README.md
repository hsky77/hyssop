# hyssop-aiodb

## 0.0.10

- Improve async MySQL connection acquire/release stability under cancellation.
- Add timeout-bounded MySQL connect and ping handling with safer reconnect cleanup.
- Roll back automatically on cursor context exceptions to avoid returning dirty transactions to the pool.
- Improve MySQL pool proxy selection to reduce unnecessary waiting on locked connections.
- Expand MySQL unit coverage for CRUD, cancellation, and rollback scenarios.
