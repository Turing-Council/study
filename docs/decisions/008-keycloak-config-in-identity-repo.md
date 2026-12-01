# ADR-008: Keycloak config lives in `Turing-Council/identity`

- **Status:** Accepted
- **Date:** 2026-12-01
- **Related Issue / Requirement:** `Turing-Council/study#30`, supersedes part of [ADR-003](003-keycloak-identity-broker.md)

## Context

ADR-003 put the council realm's OpenTofu code in this repo under `infra/keycloak/`. Since then the
council chose one Keycloak for every app (Turing Study, DTU Compass, Turing Careers), so its
config no longer belongs to one app. Two names were also in use for the realm: `turing-council`
(Turing-Council/study#30) and `turing` (a draft DTU redirect URI). Some notes assumed two Keycloak replicas, but the
council has one VM, so a second replica adds no availability.

## Decision

- The Keycloak deployment and realm config live in
  [`Turing-Council/identity`](https://github.com/Turing-Council/identity) (compose file, OpenTofu,
  runbook), not in `infra/keycloak/`. Realm changes are PRs there.
- The realm is **`turing-council`**, with **`turing-council-test`** built from the same code.
  Redirect URIs and issuer URLs use `https://id.turingcouncil.com/realms/turing-council`.
- One Keycloak replica with its own Postgres on the council VM.

Everything else in ADR-003 stands (Keycloak ≥ 26.8, `id.turingcouncil.com`, `study-web` and
`study-api`, DTU-email registration, Entra `oid`, data kept).

## Alternatives Considered

- **Keep `infra/keycloak/` here:** other apps would need PRs in the Study repo to change their own
  clients, and Study's reviewers would own council-wide settings.
- **Realm `turing`:** shorter, but `turing-council` was already in Turing-Council/study#30 and matches the org name.
  The draft DTU redirect URI changes before it is sent.

## Consequences

- Study's clients (`study-web`, `study-api`) are added by a PR to `Turing-Council/identity`.
- `infra/` in this repo stays without Keycloak code.
- One replica means a Keycloak restart briefly blocks sign-in for every app.

## Revisit Trigger

The council gets a second VM, or one app needs a realm setting the others can't accept.
