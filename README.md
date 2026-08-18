### panto-cloud

**Traces governance across an organisation and reproduces it at another scale.**

Read-only by construction · provenance in every artefact · nothing committed back


---

A Claude Project's context pane is an unversioned fork of repo truth. The moment you paste a file into it by hand, it stops tracking the org and starts rotting — no CI, no drift check, no review. It just gets quieter and more wrong, and you keep trusting it because it looks the same.

panto-cloud reads an organisation and emits a context bundle that knows when it has gone stale.

```xml
<topology org="…" generated-at="2026-08-18T09:14:02Z"
          derivation-hash="8616aaf4…" staleness-budget="P14D"
          refresh="…">
```

Every artefact can be asked whether it is still true. An assistant reading a stale bundle says so before answering from it.

### How it works

| | |
|---|---|
| **Harvest** | One paginated GraphQL query per org. Read-only. No write scope on the credential. |
| **Derive** | Deterministic. No model. Identical input produces a byte-identical derivation hash — which is what makes the weekly diff real news rather than model jitter. |
| **Render** | `TOPOLOGY.xml`, `GOVERNANCE.xml`, `AGENTS.xml` are *rendered* from the derivation, never generated. |
| **Author** | A model writes prose only, one document per pass, each seeing one slice. |
| **Validate** | Fails closed. Dangling references, missing provenance, truncated output, hallucinated repo names — any finding and nothing ships. |

### Design commitments

**Observer, never mutator.** No PR, no push, no write verb against a traced org. Where a fix is warranted, the invocation text is emitted for a human to run.

**Absence is a finding.** A missing `AGENTS.xml` means there is no declared agent fleet — not licence to infer one from commit patterns. A service with no authoritative source is omitted entirely rather than half-filled, and the omission is recorded with its reason.

**Projections are not sources.** Everything emitted carries provenance and is never committed back.

**Fail closed.** A plausible bundle that is part fiction is worse than no bundle, because nobody checks the fiction.

### Status

Pre-release. Nothing here is ratified, and the org is being scaffolded in the open. Public repos appear as they are admitted; expect the topology to change.

<sub>Built by <a href="https://devarno.com">Devarno</a> · governed under <a href="https://petrova.blog">PETROVA</a></sub>
