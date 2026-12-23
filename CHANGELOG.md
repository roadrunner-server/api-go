# Changelog

## 6.1.1 (2026-12-23)

### 🎯 Core

- 🐛 **Proto submodule restoration**: Restore the `proto/api` submodule pointer to `22b4ab8` so `redis/v1/redis.proto` and `service/v1/service.proto` match the checked-in `.pb.go` files, and add `redis` to the `clean` target in `Makefile`. See [PR #52](https://github.com/roadrunner-server/api-go/pull/52).
- 📦 **Dependencies**: Update `go.temporal.io/api` to `v1.64.6`, `google.golang.org/grpc` to `v1.86.0`, `golang.org/x/net` to `v0.65.0`, `golang.org/x/sys` to `v0.51.0`, `golang.org/x/text` to `v0.45.0`, `google.golang.org/genproto/googleapis/rpc`, and the Go toolchain to `go1.27.5`.

## [6.1.0](https://github.com/roadrunner-server/api-go/compare/v6.0.0...v6.1.0) (2026-10-11)


### Features

* **redis:** add redis.v1 RPC messages ([45a5b22](https://github.com/roadrunner-server/api-go/commit/45a5b22567f5e967d1c7e141991f54a819c1bb51))
