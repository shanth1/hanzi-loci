# 🏯 Hanzi Fractal Palace

> 🌐 **Language:** **English** | [Русский](README.ru.md)

![System Architecture Banner](docs/assets/banner_architecture.svg)

An engineering-grade mnemonic system for mastering Chinese (`RU -> EN -> CN` triangulation) with zero rote memorization. Built on a Directed Acyclic Graph (DAG) tech-tree, the Method of Loci (3D game/series maps), phonetic family rooms, and strict image type-safety.

---

## ⚡ Core Architecture

![4-Tier Hierarchy Diagram](docs/assets/diagram_tiers.svg)

1. **DAG Tech-Tree (`requires` & `#wave/N`):** Complex characters and words remain locked until all constituent primitives and roots are mastered.
2. **Spatial Palace Topology:**
   `Index Hub` ➔ `12 Macro-Clans` ➔ `200 Base Primitives` & `3D Phonetic Family Rooms` ➔ `Characters` ➔ `Compound Words`.
3. **4 Laws of Layout Physics:** Character geometry (`⿰`, `⿱`, `囗`, `辶`) is encoded via causal physics (aggressor/victim, rider/mount, cage/prisoner, vehicle/passenger), eliminating spatial left/right confusion.
4. **3D / 2D Layer Isolation (`CN` vs `EN`):**
   - **3D Furniture Scene:** Encodes Chinese graphic components, tone element (1–5), and Pinyin shift.
   - **2D Wall Billboard:** Encodes the target English keyword (`keyword_en`) and its phonetic association.
5. **Single Source of Truth (Vanilla Obsidian ➔ DB):** Atomic `.md` notes with strict YAML frontmatter and shared static assets (`vault/90_assets/`), directly parsed into the application database.

---

## 🗺 Monorepo Map

| Directory | Purpose |
| :--- | :--- |
| [`/vault/`](vault/) | **Obsidian Vault** (entry point: [`00_index_hub.md`](vault/00_system_core/00_index_hub.md)). |
| [`/vault/90_assets/`](vault/90_assets/) | Shared SVG strokes, system icons, 3D room maps, and totem visuals. |
| [`/docs/`](docs/) | Engineering specs & system documentation ([`RU`](docs/ru/) / [`EN`](docs/en/)). |
| [`/agents/`](agents/) | LLM system prompts, YAML-to-JSON validation schemas, and DAG linters. |
| [`/backend/`](backend/) | `Markdown ➔ DB` parser, static asset server, and DAG unlock API. |
| [`/frontend/`](frontend/) | Interactive Memory Palace UI and Active Recall client. |

---

## 🚀 Quick Start (Obsidian)
1. Clone the repository.
2. Open the **`/vault/`** folder as a vault in **Obsidian** (100% vanilla, no community plugins required).
3. Start at [`vault/00_system_core/00_index_hub.md`](vault/00_system_core/00_index_hub.md) and [`01_study_roadmap.md`](vault/00_system_core/01_study_roadmap.md).
