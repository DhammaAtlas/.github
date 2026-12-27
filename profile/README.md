# DhammaAtlas

**Exploring the Dhamma through connected, citation-first knowledge.**

DhammaAtlas builds open-source digital humanities tools for exploring classical Buddhist texts and teachings. We pair primary Pāli and Sinhala sources, structured knowledge graphs, and accessible interactive readers to make careful study easier for readers, researchers, and developers.

**[Open the DhammaAtlas Portal (Firebase) →](https://dhamma-atlas-nibbana.web.app/)** · [GitHub Pages Mirror](https://dhammaatlas.github.io/dhamma-atlas/)

## Featured public projects

| Project | Explore | Technology |
| --- | --- | --- |
| [DhammaAtlas Portal](https://github.com/DhammaAtlas/dhamma-atlas) | Unified bilingual (English / සිංහල) entry point to all public DhammaAtlas explorers, datasets, MCP endpoints, and the preserved archival Sinhala book reader. [Live Portal (Firebase)](https://dhamma-atlas-nibbana.web.app/) · [GitHub Pages](https://dhammaatlas.github.io/dhamma-atlas/) | HTML · CSS · JavaScript |
| [Tipiṭaka Knowledge Graph](https://github.com/DhammaAtlas/tipitaka-knowledge-graph) | Citation-first 3D/2D explorer of Buddha Jayanthi Tipiṭaka (Pāli & Sinhala) texts, 203 canonical concepts, and source-pinned receipts. [Live demo (Firebase)](https://dhamma-atlas-tipitaka.web.app/) · [ChatGPT Site](https://dhammapada-cosmos.laceypigeon64.chatgpt.site/) | JavaScript · Python · JSON · MCP |
| [Jātaka Knowledge Graph](https://github.com/DhammaAtlas/jataka-knowledge-graph) | Sinhala-first interactive Jātaka tale reader, 550-title catalogue crosswalk, character appearances, and Saṃsāra Thread. [Live demo (Firebase)](https://dhamma-atlas-jataka.web.app/) · [GitHub Pages](https://dhammaatlas.github.io/jataka-knowledge-graph/) · [ChatGPT Site](https://jataka-cosmos.laceypigeon64.chatgpt.site/) | JavaScript · HTML · CSS |
| [Buddhist Historical Atlas](https://github.com/DhammaAtlas/buddhist-historical-atlas) | Evidence-tiered South Asian historical gazetteer and bilingual SVG map separating canonical attestations, chronicle traditions, and archaeological status. [Live Atlas (Firebase)](https://dhamma-atlas-historical.web.app/) · [GitHub Pages](https://dhammaatlas.github.io/buddhist-historical-atlas/) | HTML · CSS · JavaScript · JSON |
| [Dhamma Ontology](https://github.com/DhammaAtlas/dhamma-ontology) | SHA-256-pinned shared canonical ontology (203 concepts, 82 contextual phrases) with ASCII IDs, Sinhala-script Pāli, Sinhala, English, and JSON Schema. | JavaScript · JSON · SHA-256 |
| [Dhamma Research MCP &amp; AI Skill](https://github.com/DhammaAtlas/dhamma-research-mcp) | Zero-dependency 11-tool read-only MCP gateway (stdio &amp; Streamable HTTP) spanning all 4 pillars + reusable [`dhamma-atlas-research` `SKILL.md`](https://github.com/DhammaAtlas/dhamma-research-mcp/blob/main/skills/dhamma-atlas-research/SKILL.md). | JavaScript · MCP · JSON-RPC |
| [Tipiṭaka Release Assets](https://github.com/DhammaAtlas/tipitaka-release-assets) | Versioned, quote-free, SHA-256-verified public graph datasets and manifests that power Tipiṭaka Cosmos. | JSON · SHA-256 |

## Connect your AI (MCP, URNs &amp; Grounded Skill)

- **Public Tipiṭaka HTTP MCP** (stateless Streamable HTTP, no account required):
  ```text
  https://dhammapada-cosmos.laceypigeon64.chatgpt.site/api/mcp
  ```
- **Unified 11-tool local MCP + AI Skill:** [`dhamma-research-mcp`](https://github.com/DhammaAtlas/dhamma-research-mcp) · [`dhamma-atlas-research/SKILL.md`](https://github.com/DhammaAtlas/dhamma-research-mcp/blob/main/skills/dhamma-atlas-research/SKILL.md)
- **Developer Portal &amp; `llms.txt`:** [dhamma-atlas-nibbana.web.app/developers/](https://dhamma-atlas-nibbana.web.app/developers/) · [`llms.txt`](https://dhamma-atlas-nibbana.web.app/llms.txt) · [Verify a Quote](https://dhamma-atlas-nibbana.web.app/verify/) · [Daily Study](https://dhamma-atlas-nibbana.web.app/daily/)

## Our approach

- **Evidence first:** source references, pinned editions, cryptographic provenance, and transparent review/quarantine status.
- **Connected multilingual exploration:** Pāli, Sinhala, and English knowledge graphs with accessible 2D fallbacks and parchment/night reading modes.
- **Open and reproducible:** quote-free public datasets, documented pipelines, and automated verification that respects all upstream source licences.

## Contribute

Developers, researchers, translators, and readers are welcome. Read our [Contributing Guide](https://github.com/DhammaAtlas/.github/blob/main/CONTRIBUTING.md), report a bug or source correction via an issue, or open a pull request. We value careful scholarship, respectful discussion, and useful open tools.

[Browse all public repositories](https://github.com/orgs/DhammaAtlas/repositories)
