# DhammaAtlas · ධම්ම ඇට්ලස්

[![License: MIT](https://img.shields.io/badge/License-MIT-0f766e.svg)](https://github.com/DhammaAtlas/dhamma-atlas/blob/main/LICENSE)
[![DhammaAtlas: Live](https://img.shields.io/badge/dhamma.lankaatlas.org-Live-16a34a.svg)](https://dhamma.lankaatlas.org/)
[![MCP: Public Read-Only](https://img.shields.io/badge/MCP-mcp.lankaatlas.org-2563eb.svg)](https://mcp.lankaatlas.org/api/mcp)
[![LankaAtlas Ecosystem](https://img.shields.io/badge/Ecosystem-lankaatlas.org-7c3aed.svg)](https://lankaatlas.org/)

**Open-source, MIT-licensed, citation-first digital humanities & AI research infrastructure for Pāli & Sinhala Theravāda Buddhist texts — part of the [LankaAtlas.org](https://lankaatlas.org/) ecosystem.**

**පාලි හා සිංහල ථේරවාදී බෞද්ධ ග්‍රන්ථාවලිය, බුද්ධ ජයන්ති ත්‍රිපිටකය, පන්සිය පනස් ජාතක පොත් වහන්සේ සහ බෞද්ධ ඓතිහාසික භූගෝල විද්‍යාව සඳහා වූ විවෘත (MIT), මූලාශ්‍ර-පාදක ඩිජිටල් මානවශාස්ත්‍ර සහ AI පර්යේෂණ පද්ධතිය.**

DhammaAtlas unites primary Buddha Jayanthi Tipiṭaka (Pāli & Sinhala) editions, the 550-title Sinhala Jātaka catalogue, classical South & Southeast Asian historical geography, and anti-hallucination verification tools — keeping early canonical text, commentarial/chronicle tradition, archaeological evidence, and editorial notes strictly separated.

**[Open DhammaAtlas Portal →](https://dhamma.lankaatlas.org/)** · [Quote & Passage Verifier](https://dhamma.lankaatlas.org/verify/) · [Study Pathways](https://dhamma.lankaatlas.org/pathways/) · [Daily Folio](https://dhamma.lankaatlas.org/daily/) · [Developers & Citations](https://dhamma.lankaatlas.org/developers/) · [LankaAtlas Main Portal](https://lankaatlas.org/)

---

## Live Platforms & Public Ecosystem (`*.lankaatlas.org`)

| Platform / Subdomain | Status | Repository | Purpose & Stack |
| --- | --- | --- | --- |
| [**lankaatlas.org**](https://lankaatlas.org/) | ![Live](https://img.shields.io/badge/Live-16a34a) | [**LankaAtlas/lankaatlas-portal**](https://github.com/LankaAtlas/lankaatlas-portal) | Unified bilingual Sri Lankan digital humanities gateway & AI discovery hub (`llms.txt`, `llms-full.txt`, `ecosystem.json`). *(HTML · CSS · ES Modules)* |
| [**dhamma.lankaatlas.org**](https://dhamma.lankaatlas.org/) | ![Live](https://img.shields.io/badge/Live-16a34a) | [**dhamma-atlas**](https://github.com/DhammaAtlas/dhamma-atlas) | Bilingual (English / සිංහල) archival portal with universal search, Pāli sutta quick-jump, [**Quote & Passage Verifier**](https://dhamma.lankaatlas.org/verify/), Study Pathways, Daily Folio, and BibTeX/RIS/CSL-JSON Citation Generator. *(HTML · CSS · JS · PWA)* |
| [**tipitaka.lankaatlas.org**](https://tipitaka.lankaatlas.org/) | ![Live](https://img.shields.io/badge/Live-16a34a) | [**tipitaka-knowledge-graph**](https://github.com/DhammaAtlas/tipitaka-knowledge-graph) | Interactive 3D constellation and 2D reader mapping 13 Khuddaka Nikāya BJT books, canonical concepts, and 33,000+ verified links directly to bilingual Tipitaka.lk primary-source receipts. *(JS · Python · JSON · MCP)* |
| [**jataka.lankaatlas.org**](https://jataka.lankaatlas.org/) | ![Live](https://img.shields.io/badge/Live-16a34a) | [**jataka-knowledge-graph**](https://github.com/DhammaAtlas/jataka-knowledge-graph) | Sinhala-first Puskola Jātaka library uniting the 550-title catalogue, 30 verified illustrated stories, 48-stop Saṃsāra Thread, and Scholar Desk OCR proofs keeping canonical Pāli verse separate from commentary. *(JS · HTML · CSS · JSON)* |
| [**history.lankaatlas.org**](https://history.lankaatlas.org/) | ![Live](https://img.shields.io/badge/Live-16a34a) | [**buddhist-historical-atlas**](https://github.com/DhammaAtlas/buddhist-historical-atlas) | Bilingual collision-free SVG gazetteer of 30 classical South & Southeast Asian sites and a 9-stop Buddhist Councils & Tipiṭaka transmission overlay separating canonical attestation, chronicle tradition, and archaeological status. *(HTML · CSS · SVG · JSON)* |
| [**mcp.lankaatlas.org/api/mcp**](https://mcp.lankaatlas.org/api/mcp) | ![Live](https://img.shields.io/badge/Live-16a34a) | [**dhamma-research-mcp**](https://github.com/DhammaAtlas/dhamma-research-mcp) | Zero-dependency 11-tool read-only MCP gateway (MIT) supporting stdio, Streamable HTTP, and Cloudflare Workers across all 4 public pillars + quote verification and [`dhamma-atlas-research` `SKILL.md`](https://github.com/DhammaAtlas/dhamma-research-mcp/blob/main/skills/dhamma-atlas-research/SKILL.md). *(JS · MCP · Workers)* |
| [`puredhamma.lankaatlas.org`](https://github.com/DhammaAtlas/puredhamma-cosmos) | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | [**puredhamma-cosmos**](https://github.com/DhammaAtlas/puredhamma-cosmos) | Interactive 3D/2D knowledge cosmos and scholarly reader for 855 PureDhamma.net English essays aligned with `dhamma-ontology` and SuttaCentral references. *(Three.js · JS · JSON)* |
| [`api.lankaatlas.org`](https://github.com/DhammaAtlas/dhamma-ontology) | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | [**dhamma-ontology**](https://github.com/DhammaAtlas/dhamma-ontology) | SHA-256-pinned canonical ontology (`@dhamma-atlas/ontology`) with stable ASCII IDs, Sinhala-script Pāli, Sinhala, English, Romanized aliases, and JSON Schema. *(JS · JSON · SHA-256)* |
| [`manuscripts.lankaatlas.org`](https://github.com/DhammaAtlas/manuscript-intelligence-platform) | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | [**manuscript-intelligence-platform**](https://github.com/DhammaAtlas/manuscript-intelligence-platform) | Evidence-first multilingual Buddhist manuscript research prototype: image provenance, Sinhala OCR/HTR benchmarks, witness alignment, and scholarly review. *(Python · JSON)* |
| [`research.lankaatlas.org`](https://github.com/DhammaAtlas/dhamma-research-agents) | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | [**dhamma-research-agents**](https://github.com/DhammaAtlas/dhamma-research-agents) | Local-first evidence harness using pinned read-only MCP adapters, provenance verification, and human review workflows. *(Node.js · JSON)* |
| [`maps.lankaatlas.org`](https://github.com/LankaAtlas/lankaatlas-core) | ![In Development](https://img.shields.io/badge/In%20Development-d97706) | [**LankaAtlas/lankaatlas-core**](https://github.com/LankaAtlas/lankaatlas-core) | Ancient Sri Lankan geography, historical maps, and shared spatial open-data primitives. |
| **Tipiṭaka Release Assets** | ![Open Data](https://img.shields.io/badge/Open%20Data-0284c7) | [**tipitaka-release-assets**](https://github.com/DhammaAtlas/tipitaka-release-assets) | Immutable, quote-free, SHA-256-verified release snapshots powering Tipiṭaka Cosmos and downstream research tools. *(JSON · SHA-256)* |

---

## AI Agents & MCP Quickstart

Connect AI assistants and research agents directly to our public, read-only Streamable HTTP MCP server (**zero-hallucination grounding, no API key required**):

- **Public Read-Only MCP Endpoint:** `https://mcp.lankaatlas.org/api/mcp`
- **Health Check:** `https://mcp.lankaatlas.org/healthz`
- **Ecosystem AI Discovery:** [`lankaatlas.org/llms.txt`](https://lankaatlas.org/llms.txt) · [`lankaatlas.org/llms-full.txt`](https://lankaatlas.org/llms-full.txt) · [`lankaatlas.org/ecosystem.json`](https://lankaatlas.org/ecosystem.json)
- **DhammaAtlas Discovery:** [`dhamma.lankaatlas.org/llms.txt`](https://dhamma.lankaatlas.org/llms.txt) · [`dhamma.lankaatlas.org/sitemap.xml`](https://dhamma.lankaatlas.org/sitemap.xml) · [`/search-index.json`](https://dhamma.lankaatlas.org/search-index.json) · [`/verify/misattributions.json`](https://dhamma.lankaatlas.org/verify/misattributions.json)

### Copy-Paste MCP Client Config (Claude Desktop / Cursor / Windsurf / MCP Clients)

```json
{
  "mcpServers": {
    "dhamma-atlas": {
      "url": "https://mcp.lankaatlas.org/api/mcp"
    }
  }
}
```

### CLI One-Liners

```sh
# Claude Code
claude mcp add --transport http --scope user dhamma-atlas https://mcp.lankaatlas.org/api/mcp

# Codex CLI
codex mcp add dhamma-atlas --url https://mcp.lankaatlas.org/api/mcp
```

### Stable URN Grammar

- `dhamma:concept/<id>` — Canonical Pāli/Sinhala doctrinal concept
- `dhamma:tipitaka/<sutta_uid>` — Buddha Jayanthi Tipiṭaka passage or segment receipt
- `dhamma:jataka/<id>` — Jātaka catalogue slot or verified story
- `dhamma:place/<id>` — Evidence-tiered historical site in the gazetteer
- `lanka:inscription/<id>` — Sri Lankan epigraphic / inscription record

---

## Editorial & Scholarly Principles

- **Evidence first:** Every link, receipt, and historical site carries cryptographic provenance (`SHA-256`) and explicit evidence tiers (`attested_in_canon`, chronicle/commentary, archaeological status).
- **Quote-free public files:** Public snapshots never republish copyrighted verse text; they link directly to pinned primary editions (Tipitaka.lk / Buddha Jayanthi Tipiṭaka, SuttaCentral Bilara CC0, 1895 public-domain Chalmers/Cowell Jātaka).
- **Honest scope disclosure:** Absence from an indexed snapshot reflects current coverage only and never proves absence from Buddhist literature.

## Contribute

Scholars, translators, historians, and developers are welcome. See [CONTRIBUTING.md](https://github.com/DhammaAtlas/.github/blob/main/CONTRIBUTING.md) and [SECURITY.md](https://github.com/DhammaAtlas/.github/blob/main/SECURITY.md), or [browse all public repositories](https://github.com/orgs/DhammaAtlas/repositories).
