# Architecture

OpenScalers has three code repositories. The control plane owns cluster state and coordinates work. The dataplane runs on each worker. The web app gives operators and users access to that cluster.

## Current system

```mermaid
flowchart LR
    agent["Native worker agent"] -->|"Registration and heartbeats"| api["Control plane API"]
    api -->|"Hardware, metrics, last contact"| pg["PostgreSQL"]
    web["React web app"] -->|"Password sign-in"| auth["Supabase Auth"]
    web -.->|"GET /v1/nodes pending"| api
```

- The API implements `/health`, `/v1/nodes/register`, and `/v1/nodes/heartbeat`. Browser authorization and jobs are planned work.
- PostgreSQL runs beside the API in Compose with a persistent volume. SQL migrations are applied manually.
- The agent reports host metrics and exposes local Prometheus metrics on port 9101. Its control-plane URL is currently hardcoded.
- The browser polls the node-list API every ten seconds. The corresponding CP route is pending, and browser API requests still need session authentication.

## Local development today

The [CP guide](https://github.com/Openscalers-dev/openscalers-control-plane#readme) starts the API and PostgreSQL in Compose on macOS, Linux, or Windows. The [web guide](https://github.com/Openscalers-dev/openscalers-web#readme) starts Vite separately and proxies `/v1` to the local API. The [agent](https://github.com/Openscalers-dev/opencompute#readme) runs natively to measure the worker host. Docker is not required by the current agent.

There is no complete local demo yet: the agent targets `https://api.openscalers.dev`, and the CP has no node-list route for the browser. A working sign-in or `/health` response does not confirm the full flow.

## MVP boundaries

The initial deployment has one CP host, a directly reachable worker, and one controlled Docker workload with a visible result. The planned CP stack hosts the API, production web app/reverse proxy, and private PostgreSQL service. The current Compose stack contains only the API and PostgreSQL. Supabase remains the user identity provider; the CP database stores cluster membership and permissions.

The operator configures the cluster URL and optional domain. Remote credential-bearing traffic uses the agreed HTTPS or encrypted VPN path. A worker is schedulable after local setup succeeds and the CP verifies its command endpoint.

## Worker enrollment

```mermaid
sequenceDiagram
    participant Operator
    participant Browser
    participant ControlPlane
    participant InstallScript
    participant Dataplane
    participant Docker
    Operator->>Browser: Sign in and select Add worker
    Browser->>ControlPlane: Request enrollment script
    ControlPlane-->>Browser: Script with expiring authorization
    Operator->>InstallScript: Run script on worker
    InstallScript->>InstallScript: Download verified build
    InstallScript->>Dataplane: Start bootstrap
    Dataplane->>ControlPlane: Enroll in selected cluster
    ControlPlane-->>Dataplane: Durable worker credential
    Dataplane->>Dataplane: Persist identity and credentials
    Dataplane->>Docker: Check or install and start essentials
    Dataplane->>ControlPlane: Report local bootstrap completion
    ControlPlane->>Dataplane: Verify command endpoint and identity
    ControlPlane->>ControlPlane: Mark worker ready
```

The worker operator signs in through the cluster web app and runs the supplied script on the worker. The dataplane handles subsequent registration after reboot using its saved identity and credentials. macOS download-and-run onboarding requires signed and notarized Apple Silicon and Intel releases.

## Workload execution

```mermaid
sequenceDiagram
    participant Browser
    participant ControlPlane
    participant Database
    participant Worker
    participant Docker
    Browser->>ControlPlane: Submit authenticated workload request
    ControlPlane->>Database: Persist authorized job and stable ID
    ControlPlane->>Worker: Send authenticated job command
    Worker->>Docker: Pull image and start container
    Docker-->>Worker: Execution identity and outcome
    Worker-->>ControlPlane: Report progress and result
    ControlPlane->>Database: Persist job state
    Browser->>ControlPlane: Read job status
    ControlPlane-->>Browser: Progress, result, or error
```

Retries reuse the same job ID. The CP and worker reconcile existing executions after connection loss or restart. Cleanup preserves the final result and leaves unrelated Docker resources alone.

## State and platform ownership

| Component | Owns |
| --- | --- |
| Supabase | Browser user identity and sessions |
| CP PostgreSQL | Membership, worker records/readiness, credential metadata, jobs/results, migration history |
| Dataplane disk | Stable worker identity, cluster configuration, protected credentials, recovery state |
| Docker | Essential worker processes and workload containers |

The bootstrapper performs host setup. Native monitoring reports physical host resources. Linux containers on macOS and Windows use a Linux runtime environment; host capabilities and container execution capabilities are tracked separately.

## Implementation order

Agree on contracts and permissions, then build schema/migrations and first-owner setup. Connect production hosting/authentication, signed releases, enrollment/readiness, and finally workload execution/results. Acceptance includes reboot recovery, backup/restore, and regression coverage for existing supported systems.

The [MVP roadmap](https://github.com/Openscalers-dev/openscalers-control-plane/issues/1) is the source of truth for issue order and acceptance criteria. General scheduling, multiple control planes, and arbitrary untrusted workload isolation are later work.
