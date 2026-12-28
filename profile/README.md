# DhammaAtlas · ධම්ම ඇට්ලස්

**Open, citation-first digital humanities infrastructure for Pāli & Sinhala Theravāda Buddhist texts.**

DhammaAtlas unites primary Buddha Jayanthi Tipiṭaka (Pāli & Sinhala) editions, the 550-title Sinhala Jātaka catalogue, classical South & Southeast Asian historical geography, and anti-hallucination verification tools — keeping early canonical text, commentarial/chronicle tradition, archaeological evidence, and editorial notes strictly separated.

**[Open DhammaAtlas Portal →](https://dhamma-atlas-nibbana.web.app/)** · [Quote & Passage Verifier](https://dhamma-atlas-nibbana.web.app/verify/) · [Study Pathways](https://dhamma-atlas-nibbana.web.app/pathways/) · [Daily Folio](https://dhamma-atlas-nibbana.web.app/daily/) · [Developers & Citations](https://dhamma-atlas-nibbana.web.app/developers/)

## Public Ecosystem

| Repository | Purpose & Live App | Stack |
| --- | --- | --- |
| [**dhamma-atlas**](https://github.com/DhammaAtlas/dhamma-atlas) | Bilingual (English / සිංහල) archival portal with 794-entry universal search, Pāli sutta quick-jump, **40-entry line-by-line Quote & Passage Verifier**, 6 printable Doctrine↔Story↔Place Pathways, Daily Study Folio, and BibTeX/RIS/CSL-JSON Citation Generator. [Live Portal](https://dhamma-atlas-nibbana.web.app/) · [Pages Mirror](https://dhammaatlas.github.io/dhamma-atlas/) | HTML · CSS · Vanilla JS · PWA |
| [**tipitaka-knowledge-graph**](https://github.com/DhammaAtlas/tipitaka-knowledge-graph) | Interactive 3D constellation and 2D reader mapping 13 Khuddaka Nikāya BJT books, **214 canonical concepts**, and 30,000+ verified links directly to bilingual Tipitaka.lk primary-source receipts. [Tipiṭaka Cosmos](https://dhamma-atlas-tipitaka.web.app/) · [Mirror](https://dhammapada-cosmos.laceypigeon64.chatgpt.site/) | JavaScript · Python · JSON · MCP |
| [**jataka-knowledge-graph**](https://github.com/DhammaAtlas/jataka-knowledge-graph) | Sinhala-first Puskola Jātaka library uniting the **550-title catalogue**, 30 verified illustrated stories, 48-stop Saṃsāra Thread, and Scholar Desk OCR proofs keeping canonical Pāli verse separate from commentary. [Jātaka Cosmos](https://dhamma-atlas-jataka.web.app/) · [Mirror](https://jataka-cosmos.laceypigeon64.chatgpt.site/) | JavaScript · HTML · CSS · JSON |
| [**buddhist-historical-atlas**](https://github.com/DhammaAtlas/buddhist-historical-atlas) | Bilingual collision-free SVG gazetteer of **30 classical South & Southeast Asian sites** and a **9-stop Buddhist Councils & Tipiṭaka transmission overlay** separating early canonical attestation, chronicle tradition, and archaeological status. [Historical Atlas](https://dhamma-atlas-historical.web.app/) | HTML · CSS · SVG · JSON |
| [**dhamma-ontology**](https://github.com/DhammaAtlas/dhamma-ontology) | SHA-256-pinned canonical ontology (`v0.2.0`, Tipiṭaka `v153`) covering **214 canonical concepts** and **82 contextual phrases** with ASCII IDs, Sinhala-script Pāli, Sinhala, English, Romanized aliases, and JSON Schema. | JavaScript · JSON · SHA-256 |
| [**dhamma-research-mcp**](https://github.com/DhammaAtlas/dhamma-research-mcp) | Zero-dependency **11-tool read-only MCP gateway** (`v0.5.0`, MIT) supporting stdio, Streamable HTTP, and Cloudflare Workers across all 4 public pillars + 40-entry line-by-line passage auditing and [`dhamma-atlas-research` `SKILL.md`](https://github.com/DhammaAtlas/dhamma-research-mcp/blob/main/skills/dhamma-atlas-research/SKILL.md). | JavaScript · MCP · Cloudflare Workers |
| [**tipitaka-release-assets**](https://github.com/DhammaAtlas/tipitaka-release-assets) | Immutable, quote-free, SHA-256-verified release snapshots powering Tipiṭaka Cosmos and downstream research tools. | JSON · SHA-256 |

## Connect AI Agents (Zero-Hallucination Grounding)

- **Public Tipiṭaka Streamable HTTP MCP** (stateless, no API key):
  ```text
  https://dhammapada-cosmos.laceypigeon64.chatgpt.site/api/mcp
  ```
- **Unified 11-Tool MCP + Cloudflare Worker + Grounded AI Skill:** [`dhamma-research-mcp`](https://github.com/DhammaAtlas/dhamma-research-mcp) · [`SKILL.md`](https://github.com/DhammaAtlas/dhamma-research-mcp/blob/main/skills/dhamma-atlas-research/SKILL.md)
- **Machine-Readable Manifest & Endpoints:** [`/llms.txt`](https://dhamma-atlas-nibbana.web.app/llms.txt) · [`/search-index.json`](https://dhamma-atlas-nibbana.web.app/search-index.json) · [`/verify/misattributions.json`](https://dhamma-atlas-nibbana.web.app/verify/misattributions.json) · [Developers & Citation Generator](https://dhamma-atlas-nibbana.web.app/developers/)
- **Stable URN Grammar:** `dhamma:concept/<id>` · `dhamma:jataka/<id>` · `dhamma:place/<id>` · `dhamma:tipitaka/<sutta_uid>`

## Editorial & Scholarly Principles

- **Evidence first:** Every link, receipt, and historical site carries cryptographic provenance (`SHA-256`) and explicit evidence tiers (`attested_in_canon`, chronicle/commentary, archaeological status).
- **Quote-free public files:** Public snapshots never republish copyrighted verse text; they link directly to pinned primary editions (Tipitaka.lk / Buddha Jayanthi Tipiṭaka, SuttaCentral Bilara CC0, 1895 public-domain Chalmers/Cowell Jātaka).
- **Honest scope disclosure:** Absence from an indexed snapshot reflects current coverage only and never proves absence from Buddhist literature.

## Contribute

Scholars, translators, historians, and developers are welcome. See [CONTRIBUTING.md](https://github.com/DhammaAtlas/.github/blob/main/CONTRIBUTING.md) and [SECURITY.md](https://github.com/DhammaAtlas/.github/blob/main/SECURITY.md), or [browse all public repositories](https://github.com/orgs/DhammaAtlas/repositories).
