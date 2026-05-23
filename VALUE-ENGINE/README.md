# VALUE-ENGINE

Visual diagrams of the value-creating processes in the company. Each engine = one Excalidraw file. Use this folder for value-stream maps, customer journey diagrams, revenue-engine flowcharts, delivery process maps.

## Tool: Excalidraw

All diagrams are `.excalidraw` files (JSON-based, git-diffable). Edit via:
- Obsidian Excalidraw plugin (renders inline in the vault)
- excalidraw.com (web)
- Claude via `mcp__claude_ai_Excalidraw__*` tools

## Why Excalidraw

- JSON format → Claude can read + edit nodes, connections, labels programmatically
- Obsidian plugin → embed in notes via `![[engine-name.excalidraw]]`
- Offline + version-controlled
- Free-form layout + swim-lanes (Mermaid can't do this)

## File Convention

| Filename | Scope |
|---|---|
| `core-engine.excalidraw` | Main value-stream (Lead → Sale → Delivery → Retention) |
| `sales-engine.excalidraw` | Sales pipeline detail |
| `delivery-engine.excalidraw` | Service delivery flow |
| `marketing-engine.excalidraw` | Marketing funnel |
| `value-engines.md` | Companion doc explaining each engine, written in markdown |
| `_archive/` | Old versions |

## Sync with vision-traction.md

The Value Engines should match the **Sweet-Spot** + **Beweisbarer Prozess** sections of `DOCUMENTATION/vision-traction.md`. If they drift, the diagrams are wrong, not the vision-doc.
