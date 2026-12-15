# V2X Platform

A college project for running simple V2X scenarios and viewing their results. SUMO and ns-3 are developed by teammates; this repository contains the API, orchestration, worker integration, and shared data contracts.

## Architecture

```text
React frontend ──HTTP/JSON──> FastAPI backend ──Python call──> simulation worker
                                     │                              │
                                     └── validates requests         ├── fake worker (now)
                                         tracks run status           └── SUMO/ns-3 adapter (later)
                                         returns run results
```

- **React** sends requests to the FastAPI API and displays run status and results.
- **FastAPI** is the only backend API. It validates inputs, creates and tracks runs, invokes the worker, and returns results.
- **Worker** performs the simulation work. Initially this is a deterministic Python fake worker; later it can call or adapt the team's SUMO/ns-3 simulation.
- **Contracts** define the JSON shapes shared between the frontend, backend, and worker.

The initial implementation can call the fake worker as a Python module in the same process. Keep the worker interface stable so the real simulation can replace the fake implementation without changing the frontend API. A separate worker service or job queue can be added if runs become long-running or need isolation.

## Repository layout

```text
contracts/       JSON schemas and example requests/results
orchestrator/    FastAPI application (the sole backend)
worker/          fake worker, later replaced/adapted for SUMO/ns-3
deploy/          local deployment configuration, such as Docker Compose
```

## Basic run lifecycle

1. The frontend submits a scenario to FastAPI.
2. FastAPI validates the scenario using the shared contract.
3. FastAPI creates a run ID and marks the run `queued` or `running`.
4. The worker returns metrics, or an error if it cannot complete the run.
5. FastAPI returns the run summary. Long-running execution can return the run ID first and let the frontend poll for status.

Run statuses are `queued`, `running`, `completed`, `failed`, and `cancelled`. Successful runs include metrics; failed runs include a structured error. Example payloads are in `contracts/examples/`.

## Development status

This repository currently contains the shared contracts and initial project scaffolding. The API and worker implementations are still to be built.
