# Contributing to DhammaAtlas

Thank you for your interest in contributing to **DhammaAtlas**. Developers, Pāli/Sinhala scholars, translators, proofreaders, and readers are all welcome.

## Guiding principles

1. **Evidence first, never fabricated:** Every doctrinal link, lexical attestation, or character appearance must trace back to an explicitly pinned primary or commentarial source. Do not invent claims, smooth over uncertainty, or merge distinct editions silently.
2. **Respect source licences and privacy boundaries:** Never commit copyrighted primary-source dumps, paid translations, private sermon archives, or verbatim restricted text into public repositories. Public graph assets remain quote-free and point back to authoritative primary sources.
3. **Preserve multilingual & accessibility fidelity:** Maintain Sinhala-script Pāli accuracy, Unicode NFC normalization where applicable, keyboard navigation, and accessible 2D/reduced-motion fallbacks.

## Ways to contribute

- **Source, citation, or OCR corrections:** Open an issue using the *Source / Citation / OCR Correction* template with the exact story/sutta ID, pinned edition, line or paragraph locator, and proposed reading.
- **Code, UI/UX, and accessibility improvements:** Fork or branch from `main`, keep changes focused, and run the repository's local verification and test suites before opening a pull request.
- **Documentation and translations:** Clarifications to methodology, Sinhala/English UI copy, and setup guides are always appreciated.

## Pull request workflow

1. Create a descriptive feature branch from `main` (e.g. `fix/jataka-ja28-line-42` or `docs/mcp-setup`).
2. Run the repository's unit tests, verification scripts, and build checks locally.
3. Keep generated audit reports and checksums in sync when modifying data pipelines (for example, `scripts/sync_docs.py` in `tipitaka-knowledge-graph`).
4. Open a pull request describing *what* changed, *why*, and what verification passed.

## Conduct

Please keep discussions constructive, respectful, and focused on verifiable evidence and clear engineering.
