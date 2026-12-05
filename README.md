# 🏯 Hanzi Fractal Palace

> 🌐 **Documentation Language:** **English** | [Русский](README.ru.md)

A structured mnemonic system for mastering Chinese through English (`RU -> EN -> CN`) with zero rote memorization.

---

## 🎯 What Problem Does This Solve?

Traditional Chinese learning usually fails at scale for two reasons:
1. **Brute-force grinding:** Writing characters hundreds of times and endlessly reviewing flashcards. Complex characters quickly fade or blur together.
2. **Naive mnemonics:** Inventing random stories for 3,000 individual characters. Because Chinese only has ~400 base syllables, dozens of characters share the exact same sound—causing repetitive mnemonic scenes to turn into mush after a few months.

**Hanzi Fractal Palace** solves this through structural engineering: it maps the real internal logic of Chinese characters onto familiar 3D locations (from video games, TV series, and movies) using strict collision-free rules.

---

## 🧩 How It Works (Core Mechanics)

### 1. Bottom-Up Construction (Zero Rote Shape Memorization)
Chinese is not 3,000 random drawings—it is a modular LEGO system:
- **Strokes (`01_strokes`):** Basic lines governed by 7 simple hand-movement rules.
- **200 Base Primitives (`03_primitives`):** Core visual building blocks (*water, fire, knife, tree, person, heart*) that combine to form all complex characters. Each primitive gets a distinct, high-contrast physical object totem.
- **Strict Unlock Order (`01_study_roadmap.md`):** Works like a game tech-tree—you never encounter a complex character or word until you have unlocked all of its constituent building blocks.

### 2. Phonetic Families = 3D Rooms (Anti-Mush Architecture)
85% of Chinese characters belong to **phonetic families** (4–8 characters that share a core graphic block for sound and swap out a single semantic block for meaning).
- Each phonetic family gets its own unique 3D room from a familiar game or series.
- **The base sound and core graphic block are encoded once at the room's entrance door.**
- Inside the room, individual pieces of furniture hold only the added meaning-block. Every character occupies a unique spatial spot, preventing memory interference.

### 3. Action Physics Instead of "Left / Right / Top / Bottom"
The human brain easily forgets whether an imagined object was on the left or right, but never confuses physical causality (who attacks whom, or who rides on top of whom). Component positions follow 4 physical laws:
- **Left-to-Right (`⿰`):** The left component attacks/modifies the right component.
- **Top-to-Bottom (`⿱`):** The top component stands on or crushes the bottom component.
- **Enclosure (`囗`):** The outer component traps the inner component inside a cage/room.
- **Carrier Platform (`辶`):** The bottom-left component transports the inner component like a vehicle.

### 4. Tones as 5 Elemental States
Each spot in a room is bathed in one of 5 visceral elements representing the 5 tones:
`Tone 1` — Zero-G/cosmic levitation; `Tone 2` — Fire/upward thrust; `Tone 3` — Swamp mud/crushing gravity; `Tone 4` — Lightning strike/explosion; `Tone 5` — Transparent ghost.

### 5. English Triangulation (`RU -> EN -> CN`)
Russian is used only for spatial choreography descriptions. Primary semantic keywords, definition nuances, and usage examples are anchored in **English**. To prevent visual confusion, 3D room interactions contain strictly Chinese graphic components, while English lexical hooks live in an isolated layer.

### 6. Compound Words & Grammar
- **Compound Words (`06_words`):** Multi-character words (e.g., *Electricity* + *Brain* = *Computer*) are formed by combining the established totems of their individual characters.
- **Grammar (`08_grammar`):** Chinese grammar relies on strict word order rather than inflections. Rules are stored as iconic left-to-right scene lineups that physically mirror sentence syntax.

---

## 🗺 Repository Structure

| Path | Description |
| :--- | :--- |
| `vault/` | **Obsidian Vault** (open this directory in Obsidian; zero community plugins required). |
| `vault/00_system_core/` | System core: meditation master map, study waves, stroke rules, physics laws, and sound matrices. |
| `vault/01_strokes/` .. `08_grammar/` | Atomic notes across all tiers: strokes ➔ 12 clans ➔ primitives ➔ rooms ➔ characters ➔ words ➔ idioms ➔ grammar. |
| `vault/90_assets/` | Shared static media (stroke diagrams, icons, 3D room maps, totem visuals). |
| `vault/99_templates/` | Canonical Markdown/YAML templates for all card tiers. |
| `docs/` | Engineering documentation (`docs/ru/`, `docs/en/`) and doc assets (`docs/assets/`). |
| `agents/` | AI agent prompts, JSON validation schemas, and graph integrity linters. |
| `backend/` & `frontend/` | Application skeletons for the DB parser and interactive client. |
