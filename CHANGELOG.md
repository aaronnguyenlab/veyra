# Changelog

The entries below are summarized from the README inside `veyra-1.3.2-claude.plugin`. They are the package's recorded history; they are not independently corroborated by repository tags or commits. The package README does not give a date for `1.0.0`.

## 1.3.2 — 2026-12-01

- Added the Veyra logo to the DOCX footer while retaining the style and author logos in the header.
- Added a preflight check for `assets/veyra-logo.png`.

## 1.3.1 — 2026-12-01

- Updated AI-source citation requirements across AGLC4 and the other six styles.
- Added title-selection guidance for differences between page H1 and `og:title`.
- Restored the APA page-range hyphen format recorded in Easy Cite examples.

## 1.3.0 — 2026-12-01

- Renamed the plugin to Veyra under Veyra Brand Guidelines V1.0 and updated the descriptions, seven skills, and voice guidance.
- Updated DOCX colors and footer, added the package README and brand icon.
- The package changelog says citation rules were unchanged from 1.2.1.

## 1.2.1 — 2026-12-01

- For year discrepancies between Crossref and the article page, prefer the year on the article page. Correct a user-provided year only when both sources agree on a different year; otherwise retain it and add a note.

## 1.2.0 — 2026-12-01

- Revised AI-source handling across all seven skills, including missing-information handling and links to the corresponding Easy Cite tabs.
- Updated APA duplicate-author/site handling, Unicode title preservation, DOCX preflight checks, and style-specific ordering and author-disambiguation rules.
- Added test cases TC-17 through TC-22 and the Easy Cite tab mapping.

## 1.1.0 — 2026-11-30

- Added source-existence checks and guidance for reviewing existing references and citation use in prose.
- Recorded version-specific rules for the supported styles, Vietnamese names, and additional RMIT Harvard source types.
- Added the original 16 documented test cases.

## 1.0.0 — date not recorded

- Combined seven skills into one plugin and used a shared DOCX script.
- Corrected examples in IEEE, Chicago, and RMIT Harvard.
