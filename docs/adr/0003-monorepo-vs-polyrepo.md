# ADR 0003: Use monorepo instead of polyrepo

## Status

Accepted

## Context

We need to decided the repository architecture where each services have it's own repository (polyrepo) or have a single repository for all the services (monorepo).

## Decision

Use monorepo

## Consequences

- One PR can touch two services atomically
- Avoid overhead of four separate CI configs and 4 separate dependency-update chores
- Loss of independent service deploy cadence - acceptable for a solo project
