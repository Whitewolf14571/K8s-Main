# Kubernetes Notes & Troubleshooting

Hands-on Kubernetes notes built while practicing cluster administration, RBAC, workload design, and debugging real issues. This repo is a working reference I use myself and keep updated as I learn — not a copy of course slides.

## Why this repo exists

Most K8s tutorials stop at `kubectl apply` and a green checkmark. These notes go one level deeper: what's actually happening under the hood (CSR-based auth, RBAC evaluation, API server calls without kubectl), and what happens when things break in practice.

## Structure

### `architecture-and-auth/`
How Kubernetes authenticates and authorizes requests — from a raw client certificate request through to a working `kubeconfig` context.
- Certificate Signing Request (CSR) flow for user auth
- RBAC: Roles and RoleBindings
- Merging multiple kubeconfig files across clusters
- ServiceAccount token auth — calling the API server directly with `curl`, bypassing `kubectl`, to understand what it abstracts away

### `core-workloads/`
Core workload patterns, building in complexity.
- Pod basics: `command` vs `args`
- ConfigMaps (including multi-line/folded data)
- Jobs and `backoffLimit`
- Init containers: single container setup tasks
- Init containers: multiple containers with dependency checks (wait-for-service pattern)
- Native sidecar containers (`restartPolicy: Always` init container, K8s 1.28+) — background process running alongside the main container

### `troubleshooting-cases/`
Real debugging cases from project work, written as: symptom → investigation (`kubectl` commands, logs) → root cause → fix → prevention. This is the section I go back to most — it's easier to recall a real incident than a memorized command.

## How I use this repo

Each file is written in my own words as I learn the concept, not pasted directly from a course — writing it out is part of how I retain it. YAML/commands are kept as working reference; the explanation above each one is the part I actually go back and re-read.

Open to feedback — if you spot something wrong or have a cleaner way to do it, open an issue.
