# Specs

Design documents live here, one file per topic: `docs/<topic>.md`.

A spec answers three things:

1. **Problem** — what forced this decision
2. **Decision** — what we're doing, concretely enough to build from
3. **Not doing** — what was deliberately left out, and why

Open questions belong in the document, marked so they're easy to find:

```markdown
> **Open:** do tokens survive a proxy node restart, or is re-issuance cheap enough?
```

A merged spec with open questions is fine. A merged spec that hides them is not.

## Planned

From the [README](../README.md) next steps — nothing written yet:

- `artist-api.md` — endpoints a self-hosted artist exposes
- `signed-tokens.md` — issuance, validation, expiry, revocation
- `metadata-schema.md` — what the platform caches for offline artists
- `proxy-nodes.md` — node setup and DDoS mitigation
