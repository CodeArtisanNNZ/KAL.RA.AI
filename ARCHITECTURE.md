# KAL.RA AI architecture

`app.py` is the desktop entry point. `brain.py` handles assistant decisions, and the modules in `tools/` implement actions on the Windows host.

## Components

| Component | Source | Responsibility |
| --- | --- | --- |
| Configuration | `config.json`, `config.py` | Resolve configured folders against the current Windows user. |
| Host actions | `security/permissions.py`, `tools/` | Review permission handling alongside any tool that reads files or changes host state. |
| Local memory | `memory/database.py`, `tools/memory_tools.py` | Persistence and assistant-facing memory operations. |

## Maintenance

Use `tests/test_brain.py` when changing command interpretation. Keep the local memory database and its SQLite sidecar files outside version control.
