# AEGIS

A proof-of-concept Endpoint Detection and Response (EDR) prototype built to explore end-to-end Windows endpoint telemetry, secure agent-to-server communication, message-driven alert pipelines, and remote process response.

AEGIS was developed as a local research and engineering prototype and has never been deployed to a production environment.

---

## System Overview

AEGIS is split into three decoupled components that mirror how modern endpoint security platforms operate:

```text
+-----------------------------------+
|  Windows Endpoint (AEGIS_agent)   |
|  - ETW Process Monitor (Go)       |
|  - API Hooking Sensor (C++ DLL)   |
|  - Remote Process Termination     |
+-----------------+-----------------+
                  |  gRPC over mTLS (TLS 1.3)
                  v
+-----------------------------------+
|  Control Plane (AEGIS_backend)    |
|  - gRPC Ingestion & Rate Limiting |
|  - NATS JetStream (Alerts/Cmds)   |
|  - PostgreSQL Storage & REST API  |
+-----------------+-----------------+
                  |  HTTP REST API
                  v
+-----------------------------------+
|  Web Console (aegis-frontend)     |
|  - Live Alert Feed & Charts       |
|  - Remote Command Terminal        |
+-----------------------------------+
```

1. **Endpoint Agent (`AEGIS_agent`):** Runs on Windows (either interactively or as a Windows Service), monitors process creation and sensitive API activity, streams telemetry to the backend, and executes remote termination commands.
2. **Backend Control Plane (`AEGIS_backend`):** Authenticates agents via mutual TLS (mTLS), buffers incoming telemetry and outgoing commands through NATS JetStream, persists alerts to PostgreSQL, and exposes a REST API for the dashboard.
3. **Web Console (`aegis-frontend`):** Provides a Next.js dashboard for viewing incoming alerts, severity distribution charts, and sending remote kill commands to connected agents.

---

## Key Capabilities

### Endpoint Agent (`AEGIS_agent`)
- **Real-Time Windows ETW Monitoring:** Subscribes to the Windows Kernel-Process ETW provider to capture process launches and command-line arguments, paired with a configurable process whitelist (`whitelist.txt`) and event deduplication to reduce noise.
- **User-Mode API Hooking (`core/sensor.cpp`):** Uses MinHook in a native C++ sensor module to monitor process creation (`CreateProcessW`), outbound network connections (`connect`), and file writes (`CreateFileW`).
- **Basic Anti-Tampering:** Intercepts `OpenProcess` calls attempting to terminate the agent's own process ID and denies access while raising a high-severity alert.
- **Remote Active Response:** Listens on a persistent command stream to terminate target processes by PID or command-line pattern via native Windows APIs.

### Backend Control Plane (`AEGIS_backend`)
- **Secure Agent Transport:** Enforces gRPC over **mTLS (TLS 1.3)** with client-certificate verification and per-agent token-bucket rate limiting.
- **Asynchronous Event Pipeline:** Uses **NATS JetStream** streams (`Alerts_Stream` and `COMMANDS`) to decouple alert ingestion, database writes, and remote command delivery.
- **Alert Storage and Rule Schema:** Persists alerts and detection rules in **PostgreSQL** via GORM and exposes `GET /api/alerts` and `POST /api/command` endpoints through Gin.

### Web Console (`aegis-frontend`)
- **Alert Monitoring Dashboard:** Polls the backend API to display recent endpoint alerts and severity charts (Recharts) with light, dark, and slate themes.
- **Command Dispatch UI:** Includes a collapsible web terminal widget to issue process-termination commands through the backend to the agent.

---

## Repository Structure

```text
AEGIS/
├── AEGIS_agent/                # Windows Go agent + C++ MinHook sensor
│   ├── core/                   # Native C++ hooking source (sensor.cpp, MinHook.h)
│   ├── main.go                 # Windows Service, ETW monitor, gRPC client & response
│   └── whitelist.txt           # Excluded noisy Windows system processes
├── AEGIS_backend/              # Go gRPC server, NATS JetStream worker & Gin REST API
│   ├── api/proto/              # Protocol Buffers definitions & generated gRPC code
│   ├── cmd/api/                # Main control plane entrypoint
│   ├── cmd/agent_sim/          # Simple gRPC client simulator for testing
│   ├── config/                 # Environment configuration loader
│   └── internal/               # PostgreSQL adapter & gRPC Sentinel handlers
└── aegis-frontend/             # Next.js + TypeScript + Tailwind CSS web console
    ├── app/                    # Dashboard page and styling
    └── components/             # Process tree UI and web terminal emulator
```

---

## Technology Overview

- **Endpoint Agent:** Go, C++, Windows ETW, MinHook, Windows Service API
- **Backend & Messaging:** Go, gRPC (mTLS / TLS 1.3), Protocol Buffers, NATS JetStream, Gin, GORM, PostgreSQL
- **Web Frontend:** Next.js, React, TypeScript, Tailwind CSS, Recharts, Axios

---

## Current Scope and Prototype Limitations

Because AEGIS was paused at an early prototype stage and never deployed to production, several components remain incomplete or simulated:

- **Local Development Only:** No Docker Compose, production deployment manifests, or TLS certificate generation scripts are bundled in this repository.
- **Dashboard Mocks:** The process tree view uses static sample data and the Host Isolation button is a UI placeholder; active alerting and command dispatch are wired for a local single-agent demo (`agent-123`).
- **Prototype API Security:** While agent-to-backend gRPC uses mTLS, the local Gin REST API does not yet implement user authentication or restricted CORS.
- **No Kernel Driver or File Quarantine:** Hooking operates in user mode alongside ETW telemetry; file quarantine and host network isolation are not implemented.

---

## Project Status

Archived proof-of-concept prototype (never deployed). Maintained as a reference implementation for Windows telemetry collection, mTLS gRPC transport, and event-driven Go backend architecture.
