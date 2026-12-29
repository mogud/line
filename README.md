# Line

Dual-channel game server framework in **Lin 0.22.0-beta.3**: serialized out-of-game logic with multi-entity transactions (`core` + `runtime/logic`) cleanly separated from low-latency stateful in-game scene rooms (`transport/mux` + `runtime/scene`).

基于 **Lin 0.22.0-beta.3** 的双通道游戏服务端框架：将**局外无状态逻辑（玩家命令与事件串行 + 框架化多实体事务）**与**局内有状态实时场景（低延迟内存房间）**彻底解耦，框架本体零业务依赖。

---

## Architecture / 架构与目录结构

![Line Architecture](docs/architecture.svg)

```text
line/
├── lin.toml                     # Depends on lin-community/redis & lin-community/mongo
├── src/
│   ├── core/                    # Zero-I/O abstractions: error, protocol, mailbox, multi-entity UoW, logic, scene
│   ├── transport/               # Persistent length-prefixed TCP Conn/Server & backpressure-isolated Mux
│   ├── runtime/                 # Reusable runtimes: Session, Scheduler(shardId), LogicGateway/Worker, ScenePlacement/Gateway/Host
│   └── adapters/                # Pluggable Store & Coordinator adapters (memory, mongo, redis)
└── examples/
    └── arena/                   # Standalone external example package depending purely on line public APIs
```

---

## Highlights / 核心特性

- **Zero Business Coupling**: `src/` contains zero game-specific models or commands; `examples/arena` proves standalone external usage.
- **Generic Multi-Entity Unit of Work**: Arbitrary `EntityKey(kind, id)` participation (bounded by `MAX_TX_ENTITIES = 8`), typed `EntityCodec[T]`, automatic version CAS, idempotent receipt replay (`id-reused` detection), and transactional outbox.
- **Unified Per-Player Serial Semantics**: External player commands and internal `PlayerEvent`s share the same `Mailbox` key ordering.
- **Dual-Channel Isolation**: In-game combat runs over multiplexed `transport.Mux` streams into per-room `RoomEngine` coroutines without blocking out-of-game player queues, and reports sealed `RoomOutcome` settlements back to the logic shard.
- **Cloud-Native & K8s Ready**: Zero hardcoded `127.0.0.1`, full `FromEnv()` configuration with `POD_IP` fallback, `HealthState` liveness/readiness/draining probes, structured redacted key=value logging, and bounded graceful drain.

---

## Verification / 验证

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
lin test --race --no-cache
```

Run the standalone dual-channel example:

```bash
cd examples/arena
lin test --race --no-cache
```

## License

[Apache-2.0](LICENSE)
