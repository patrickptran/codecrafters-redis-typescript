# Redis-Inspired In-Memory Database

A Redis-compatible in-memory database built from scratch in TypeScript.

The goal was to understand how high-performance in-memory data stores actually work — the protocol, the data structures, concurrency, transactions, and replication — by implementing the core pieces myself.

## Features

### Data Types & Commands
- **Strings**: `SET`, `GET`, `INCR`, `SET` with `PX` expiry, `TYPE`
- **Lists**: `RPUSH`, `LPUSH`, `LRANGE`, `LLEN`, `LPOP`, `BLPOP` (blocking)
- **Streams**: `XADD` (with auto-generated IDs), `XRANGE`, `XREAD` (including blocking reads and `$`)

### Transactions & Concurrency Control
- Full transaction support: `MULTI`, `EXEC`, `DISCARD`
- Command queueing during transactions
- Optimistic locking with `WATCH` / `UNWATCH` and key modification tracking

### Replication
- Master/replica roles
- Replication handshake (`PING` → `REPLCONF` → `PSYNC`)
- Empty RDB transfer
- Command propagation from master to connected replicas
- `INFO replication`

### Protocol & Networking
- RESP protocol encoding/decoding
- Concurrent client handling over TCP
- Proper error replies and edge-case handling

## Tech Stack

- **Language**: TypeScript
- **Runtime**: Bun
- **Networking**: Node.js `net` module
- **Architecture**: Command pattern with separate handlers for strings, lists, streams, transactions, and replication

## Project Structure

```text
app/
├── main.ts                      # TCP server entry point & CLI argument parsing
├── main.test.ts
├── command.ts                   # Central command router
├── types.ts
├── config/
│   └── server-config.ts         # Server configuration (port, role, replication settings)
├── commands/
│   ├── string-commands.ts       # SET, GET, INCR, expiry
│   ├── list-commands.ts         # RPUSH, LPUSH, LRANGE, LLEN, LPOP, BLPOP
│   ├── stream-commands.ts       # XADD, XRANGE, XREAD (blocking)
│   ├── transaction-commands.ts  # MULTI, EXEC, DISCARD, command queueing
│   ├── watch-commands.ts        # WATCH / UNWATCH + key modification tracking
│   └── replication-manager.ts   # Handshake, PSYNC, command propagation
└── utils/
    └── parser.ts                # RESP encoding / decoding
```

## Running Locally

```bash
# Requires Bun
bun install
bun run app/main.ts

# Or with custom port
bun run app/main.ts --port 6380

# Run as replica
bun run app/main.ts --port 6381 --replicaof "localhost 6379"
```

You can then connect with any Redis client:

```bash
redis-cli -p 6379
```

## What I Learned

Building this forced me to go deeper than just calling Redis APIs:

- How the RESP protocol is framed and parsed over TCP
- Designing concurrent access to shared in-memory state
- Implementing blocking commands (`BLPOP`, blocking `XREAD`) correctly
- Transaction isolation and optimistic concurrency control
- The mechanics of Redis replication (handshake, offset, command propagation)

## Disclaimer

This is a learning project, not a production Redis replacement.  
It implements a substantial subset of Redis behavior for educational purposes.
