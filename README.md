# Order Management Microservices with gRPC

[![CI](https://github.com/snipep/Order-Managment-Micro-Services-gRPC-/actions/workflows/ci.yml/badge.svg)](https://github.com/snipep/Order-Managment-Micro-Services-gRPC-/actions/workflows/ci.yml)

Two Go services that talk over gRPC:

- **orders** stores orders in memory. It serves gRPC on `:9000` and HTTP on `:8000`.
- **kitchen** serves an HTML page on `:8001` that creates an order through the orders service and lists the results.

## Run

Requires Go 1.26 or newer. Start each service in its own terminal:

```bash
make run-orders
make run-kitchen
```

Then open <http://localhost:8001>.

| Variable | Used by | Default |
| --- | --- | --- |
| `ORDERS_ADDR` | kitchen | `127.0.0.1:9000` |

The Protocol Buffers definition is in `protobuf/`.

This is a learning project: orders are lost on restart, every page load creates one, and connections are not encrypted or authenticated.
