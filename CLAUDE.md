# CLAUDE.md

## Project Overview

This project (`call_spdk`) demonstrates how an application can call SPDK (Storage Performance Development Kit) RPC methods directly by importing the `rpc` modules, bypassing the standard `rpc.py` script. It communicates with a running SPDK target over a Unix socket or TCP using JSON-RPC.

## Project Structure

```
call_spdk/
├── test_spdk.py       # Main entry point — connects to SPDK target and queries NVMe-oF subsystems
├── rpc/               # SPDK RPC client library (adapted from SPDK's scripts/rpc/)
│   ├── __init__.py    # Package init — re-exports all RPC submodules
│   ├── client.py      # JSONRPCClient — socket-based JSON-RPC transport
│   ├── nvmf.py        # NVMe-oF subsystem RPC methods
│   ├── bdev.py        # Block device RPC methods
│   ├── iscsi.py       # iSCSI target RPC methods
│   ├── lvol.py        # Logical volume RPC methods
│   ├── vhost.py       # Vhost RPC methods
│   ├── app.py         # Application-level RPC methods
│   ├── log.py         # Log configuration RPC methods
│   ├── nbd.py         # NBD (Network Block Device) RPC methods
│   ├── net.py         # Network interface RPC methods
│   ├── pmem.py        # Persistent memory RPC methods
│   └── subsystem.py   # Subsystem management RPC methods
└── README.md
```

## Language and Runtime

- **Language:** Python 2/3
- **Dependencies:** Standard library only (`json`, `socket`, `time`)
- **No external packages required**

## How to Run

```bash
sudo python test_spdk.py
```

Requires a running SPDK target with a JSON-RPC socket at `/var/tmp/spdk.sock` (port 5260).

## Key Concepts

- **JSONRPCClient** (`rpc/client.py`): Connects via Unix socket (paths starting with `/`) or TCP (IPv4/IPv6) and sends JSON-RPC 2.0 requests.
- **SPDKTgt** (`test_spdk.py`): Wrapper class that creates a `JSONRPCClient` with configurable server address, port, verbosity, and timeout.
- RPC modules under `rpc/` each expose functions that call specific SPDK methods (e.g., `rpc.nvmf.get_nvmf_subsystems`).

## Code Style

- No linter or formatter is configured.
- Follow existing conventions: classes use `CamelCase`, functions use `snake_case`.
- Docstrings use Google-style Args/Returns sections (see `rpc/nvmf.py` for examples).
