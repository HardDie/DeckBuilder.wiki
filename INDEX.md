# Developer wiki

Module-level notes for people working in this Go repo. Product vision and HTTP contracts stay in [CURSOR.md](../../CURSOR.md). Decisions stay in [architecture ADRs](../architecture/INDEX.md). User scenarios stay in [use cases](../use-cases/INDEX.md).

## Read first

1. [Overview](overview.md) — request flow, two fsentry handles, on-disk layout
2. [Application](application.md) — composition root
3. [Config](config.md) — paths and generate limits

## HTTP layers

4. [API](api.md) — route registration and swagger types
5. [Servers](servers.md) — HTTP adapters
6. [Services](services.md) — rules (filter, generate, search, replace)
7. [Repositories](repositories.md) — images, zip, config paths
8. [DB](db.md) — fsentry mapping, fields, methods

## Shared types and helpers

9. [Entities, DTOs, TTS JSON](entities-dto.md)
10. [Helpers](helpers.md) — errors, network, fs, images, progress, page_drawer
11. [Cmd and tools](cmd-tools.md)

## Layer rule (short)

```text
cmd → application → api + servers → services → repositories → db
                                      ↘ generator uses page_drawer, tts_entity, progress, fs
```

Servers must not import fsentry. `internal/api` must not contain business rules.
