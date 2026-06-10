# Redis From Scratch

A Redis-compatible in-memory key-value store built from the ground up in Go. It speaks the RESP (Redis Serialization Protocol) wire protocol, handles both string and hash data types, supports concurrent clients safely, and persists data to disk automatically.

---

## Table of Contents

- [Problem Statement & Solution](#problem-statement--solution)
- [System Architecture & Approach](#system-architecture--approach)
- [Database Design](#database-design)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Execution Modes & Execution Outputs](#execution-modes--execution-outputs)
- [Project Structure](#project-structure)
- [Contact](#contact)

---

## Problem Statement & Solution

### The Problem

Redis is widely used but often treated as a black box. Developers rely on it daily without understanding how a TCP server accepts commands, how the RESP protocol frames messages, how concurrent reads and writes stay safe, or how data survives a restart. There is no straightforward reference implementation in Go that covers all these concerns together in a minimal, readable codebase.

### Our Solution & Approach

This project rebuilds the core of Redis from scratch in Go. It listens on the standard Redis port (6379), parses the RESP protocol byte-by-byte, dispatches commands to typed handlers, guards shared state with read-write mutexes, and flushes the in-memory store to a binary `dump.rdb` file every second using Go's `encoding/gob` package. On startup it reads `dump.rdb` back to restore the previous state. The result is a server that any standard Redis client — including `redis-cli` — can connect to and use without modification.

---

## System Architecture & Approach

```
redis-cli  ──TCP:6379──►  main.go (TCP listener)
                               │
                               ▼
                          resp.go (RESP parser)
                               │
                        parse() returns Value
                               │
                               ▼
                         handler.go (command dispatch)
                     handlers map[string]func([]Value)Value
                               │
                    ┌──────────┼──────────┐
                    ▼          ▼          ▼
               String ops   Hash ops   Meta ops
            (SET/GET/DEL)  (HSET/HGET) (PING/EXISTS)
                    │
                    ▼
               store.go (in-memory store)
           map[string]storeValue + sync.RWMutex
                    │
                    ▼
               rdb.go (persistence)
           gob encode → dump.rdb  (every 1s)
           gob decode ← dump.rdb  (on startup)
```

**Request lifecycle:**

1. The TCP listener in `main.go` accepts a connection and spawns a goroutine per client.
2. `resp.go` reads the raw bytes from the buffered reader and parses them into a `Value` struct following the RESP protocol.
3. `main.go` extracts the command name and argument list from the parsed `Value`.
4. The command name is looked up in the `handlers` map in `handler.go`. Unknown commands return a RESP error immediately.
5. The matched handler reads or writes to the `store` map in `store.go`, acquiring the appropriate lock.
6. The handler returns a `Value`, which `resp.go` serialises back to RESP bytes and writes to the connection.
7. In the background, `rdb.go` wakes up every second and gob-encodes the entire store to `dump.rdb`.

---

## Database Design

### Schema Structure

There is no SQL schema. The store is a single Go `map[string]storeValue` where each entry can hold either a plain string or a nested hash map.

### Entity-Relationship Diagram (ERD)

```
┌─────────────────────────────────────────┐
│               store                     │
│   map[string]storeValue                 │
│                                         │
│   key (string)  ──►  storeValue         │
└─────────────────────────────────────────┘
                            │
              ┌─────────────┴─────────────┐
              │                           │
   ┌──────────────────┐       ┌───────────────────────┐
   │  String Entry    │       │     Hash Entry         │
   │                  │       │                        │
   │  Bulk   string   │       │  HashStore map[string] │
   │  IsHash false    │       │            string      │
   └──────────────────┘       │  IsHash    true        │
                              └───────────────────────┘
```

### Data Dictionary / Schema Highlight

| Field       | Type                | Description                                                        |
|-------------|---------------------|--------------------------------------------------------------------|
| `key`       | `string`            | The top-level Redis key used in all commands                       |
| `Bulk`      | `string`            | Stores the value when the entry is a plain string type             |
| `HashStore` | `map[string]string` | Stores field-value pairs when the entry is a hash type             |
| `IsHash`    | `bool`              | Discriminator flag — `false` for string entries, `true` for hashes |

**RESP Value struct** (used for protocol parsing and serialisation):

| Field     | Type      | Description                                      |
|-----------|-----------|--------------------------------------------------|
| `typ`     | `string`  | RESP type: `string`, `bulk`, `integer`, `array`, `error`, `null` |
| `str`     | `string`  | Used for simple strings and error messages       |
| `integer` | `int`     | Used for integer responses                       |
| `bulk`    | `string`  | Used for bulk string data                        |
| `array`   | `[]Value` | Used for array responses (recursive)             |

**Persistence format:** The entire `store` map is serialised to `dump.rdb` using Go's `encoding/gob` binary format. The file is overwritten from offset 0 on every write cycle.

---

## Features

- Full RESP (Redis Serialization Protocol) parser and serialiser built from scratch
- TCP server listening on port 6379 — compatible with any standard Redis client
- String commands: `PING`, `SET`, `GET`, `DEL`, `MSET`, `MGET`, `EXISTS`
- Hash commands: `HSET`, `HGET`, `HDEL`, `HEXISTS`
- Concurrent client support using goroutines (one goroutine per connection)
- Thread-safe store access using `sync.RWMutex` (shared read locks, exclusive write locks)
- Automatic persistence — store is written to `dump.rdb` every second in the background
- Crash-safe shutdown — a `SIGINT` handler flushes the store to disk before exit
- Data recovery on restart — `dump.rdb` is loaded at startup to restore previous state
- Proper RESP error responses for unknown commands and wrong argument counts
- Type safety enforcement — mixing string and hash operations on the same key returns a `WRONGTYPE` error

---

## Tech Stack

| Layer           | Technology              | Purpose                                           |
|-----------------|-------------------------|---------------------------------------------------|
| Language        | Go 1.23.3               | Core implementation language                      |
| Networking      | `net` (stdlib)          | TCP listener and connection handling              |
| Protocol        | RESP (hand-rolled)      | Redis Serialization Protocol parser/serialiser    |
| Concurrency     | `sync.RWMutex`          | Concurrent read-write access to the in-memory store |
| Persistence     | `encoding/gob` (stdlib) | Binary serialisation of the store to `dump.rdb`  |
| Signal handling | `os/signal` (stdlib)    | Graceful shutdown on `SIGINT` (Ctrl+C)            |
| Build system    | Go modules (`go.mod`)   | Dependency and module management                  |

---

## Getting Started

### Prerequisites

- Go 1.23.3 or later — [https://go.dev/dl/](https://go.dev/dl/)
- A Redis client for testing, such as `redis-cli` — install via your system package manager:

  ```bash
  # Ubuntu / Debian
  sudo apt install redis-tools

  # macOS
  brew install redis
  ```

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/sahana-selva/redis-from-scratch.git
   cd redis-from-scratch
   ```

2. Run directly with:

   ```bash
   go run .
   ```

   Or build a binary and run it:

   ```bash
   go build -o redis-server .
   ./redis-server
   ```

3. Connect using `redis-cli` in a separate terminal:

   ```bash
   redis-cli
   ```

   The server listens on `localhost:6379` by default.

4. To stop the server, press `Ctrl+C`. The store will be flushed to `dump.rdb` before exit.

---

## Execution Modes & Execution Outputs

### Sample / Quick Run

Start the server:

```
$ go run .
Listening on port 6379...
```

Connect and run a few commands:

```
$ redis-cli
127.0.0.1:6379> PING
PONG

127.0.0.1:6379> SET name Alice
OK

127.0.0.1:6379> GET name
"Alice"

127.0.0.1:6379> MSET city Chennai country India
OK

127.0.0.1:6379> MGET city country
1) "Chennai"
2) "India"

127.0.0.1:6379> EXISTS name
(integer) 1

127.0.0.1:6379> DEL name
(integer) 1

127.0.0.1:6379> GET name
(nil)
```

### Full Run

Includes hash operations, type enforcement, and persistence verification:

```
$ redis-cli
127.0.0.1:6379> HSET user:1001 name Alice age 30 role engineer
(integer) 3

127.0.0.1:6379> HGET user:1001 name
"Alice"

127.0.0.1:6379> HGET user:1001 age
"30"

127.0.0.1:6379> HEXISTS user:1001 role
(integer) 1

127.0.0.1:6379> HEXISTS user:1001 salary
(integer) 0

127.0.0.1:6379> HDEL user:1001 age
(integer) 1

127.0.0.1:6379> HGET user:1001 age
(nil)

# Type enforcement — attempting a string operation on a hash key
127.0.0.1:6379> GET user:1001
(error) WRONGTYPE Operation against a key holding the wrong kind of value

# Persistence — stop the server with Ctrl+C
^C
Writing to dump.rdb

# Restart and verify data survived
$ go run .
Listening on port 6379...

$ redis-cli
127.0.0.1:6379> HGET user:1001 name
"Alice"
```

**Persistence file:** `dump.rdb` is a binary file written in Go's `gob` format. It is created in the same directory as the server binary. The background writer updates it every second; on a clean shutdown (`Ctrl+C`) a final write is performed before exit.

There are no image or CSV output files generated by this project. All output is produced over the RESP protocol and observed directly in `redis-cli` or any compatible client.

---

## Project Structure

```
redis-from-scratch/
├── main.go       # TCP server entry point, connection loop, command dispatch
├── resp.go       # RESP protocol parser and serialiser (Value type + read/write functions)
├── handler.go    # Command handler registry and all command implementations
├── store.go      # In-memory store definition (map + RWMutex)
├── rdb.go        # Persistence layer: read/write dump.rdb, background flush, SIGINT handler
├── dump.rdb      # Binary persistence file (auto-generated at runtime, gob format)
├── go.mod        # Go module definition
├── .gitignore    # Excludes the compiled binary and OS-specific files
└── README.md     # Project documentation
```

### File Responsibilities

| File         | Responsibility                                                                 |
|--------------|--------------------------------------------------------------------------------|
| `main.go`    | Opens the TCP listener on `:6379`, accepts connections, spawns per-client goroutines, and routes parsed commands to handlers |
| `resp.go`    | Defines the `Value` struct, implements `parse()` for reading RESP from a buffered reader, and implements `writeRESP()` for serialising responses back to bytes |
| `handler.go` | Holds the `handlers` map from command strings to functions, and contains the full implementation of every supported command |
| `store.go`   | Defines `storeValue` and the global `store` map with its `sync.RWMutex` |
| `rdb.go`     | Opens `dump.rdb` on startup, decodes the store from it, runs a background goroutine that writes the store every second, and registers a `SIGINT` handler for graceful shutdown |
| `dump.rdb`   | Binary file produced at runtime; contains the gob-encoded store snapshot |
| `go.mod`     | Declares the module name (`redis`) and the minimum Go version (`1.23.3`) |

---

## Contact

If you have any questions or feedback, feel free to reach out.

- Sahana — [@sahana-selva](https://github.com/sahana-selva)
