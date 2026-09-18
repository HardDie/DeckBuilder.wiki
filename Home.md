# DeckBuilder wiki

Developer notes for the **Go HTTP backend**. The GUI is a separate repo. Product intro and TTS Saved Objects path: [README](https://github.com/HardDie/DeckBuilder#readme). HTTP contract and agent rules: [CURSOR.md](https://github.com/HardDie/DeckBuilder/blob/master/CURSOR.md).

| Page | What it covers |
|---|---|
| [Overview](Overview) | Request flow, two fsentry handles, on-disk layout, IDs |
| [Application](Application) | Composition root in `internal/application` |
| [Config](Config) | Paths, generate limits, `Games()` vs `gamesPath` |
| [API](API) | Route registration and swagger types |
| [Servers](Servers) | HTTP adapters |
| [Services](Services) | Rules: catalog, generate, search, replace, system, TTS |
| [Repositories](Repositories) | Images, zip, config paths |
| [DB](DB) | fsentry mapping, fields, methods, callers |
| [Entities and DTOs](Entities-and-DTOs) | Domain vs GUI JSON vs TTS JSON |
| [Helpers](Helpers) | errors, network, fs, images, progress, page_drawer |
| [Cmd and tools](Cmd-and-tools) | `cmd/deck_builder`, `web/`, `tools/` |

## Layer rule

```text
cmd → application → api + servers → services → repositories → db
                                      ↘ generator uses page_drawer, tts_entity, progress, fs
```

Servers must not import fsentry. `internal/api` must not contain business rules.

Decisions: [docs/architecture](https://github.com/HardDie/DeckBuilder/tree/master/docs/architecture). Scenarios: [docs/use-cases](https://github.com/HardDie/DeckBuilder/tree/master/docs/use-cases).
