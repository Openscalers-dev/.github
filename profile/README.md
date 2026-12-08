# OpenScalers

OpenScalers connects worker machines to an operator-run control plane so users can run container workloads through a web interface.

## Start here

| Repository | Responsibility | Startup guide |
| --- | --- | --- |
| [Control plane](https://github.com/Openscalers-dev/openscalers-control-plane) | Worker registry and metrics; enrollment and jobs are planned | [README](https://github.com/Openscalers-dev/openscalers-control-plane#readme) |
| [Dataplane](https://github.com/Openscalers-dev/opencompute) | Host metrics and reporting; bootstrap and Docker jobs are planned | [README](https://github.com/Openscalers-dev/opencompute#readme) |
| [Web](https://github.com/Openscalers-dev/openscalers-web) | Sign-in and a node table; API integration and jobs are planned | [README](https://github.com/Openscalers-dev/openscalers-web#readme) |

The dataplane repository is currently named `opencompute`. Ask a maintainer for access to private repos and development Supabase settings. Each startup guide covers macOS, Linux, and Windows.

## Where we are

Agents on Linux, Windows, and macOS register and send metrics to the Go API, which stores them in PostgreSQL. The web app has Supabase sign-in and a node table; the node-list API is still being built. Script-based enrollment and Docker jobs are the next stage.

For local development, start the CP/database stack, then the web app. The agent still targets the hosted API, and the local node-list route is pending, so the full local flow is not connected yet. See the per-repo guides for commands and expected results.

## MVP design

```mermaid
flowchart LR
    browser["Web browser"] -->|"Sign in"| auth["Supabase Auth"]
    browser -->|"Enroll workers and request jobs"| cp["Control plane API"]
    cp -->|"Persist cluster state"| db["PostgreSQL"]
    cp -->|"Authenticated job commands"| worker["Worker node-client"]
    worker -->|"Readiness, metrics, and results"| cp
    worker -->|"Pull and run images"| docker["Docker runtime"]
```

This diagram shows the target flow. The [architecture guide](https://github.com/Openscalers-dev/.github/blob/main/docs/architecture.md) separates current behavior from planned work and explains enrollment.

## Pick up work

Use the [shared sprint board](https://github.com/orgs/Openscalers-dev/projects/1) for status and the [MVP roadmap](https://github.com/Openscalers-dev/openscalers-control-plane/issues/1) for priorities and dependencies. Assign an issue before starting, work on a branch, and link the issue in your PR. Keep startup instructions and relevant regression tests current as behavior changes.
