# Veyra user guide

This guide describes the Claude plugin package `veyra-1.3.2-claude.plugin` recorded in the unpublished draft release `v1.3.2`. It does not describe or imply ChatGPT compatibility.

## What Veyra does

Veyra creates in-text citations or footnotes and reference entries from source links, URLs, or DOIs. Its package instructions say to check bibliographic details against original sources and flag information that still needs verification instead of filling gaps with invented details.

## Using Veyra

1. Provide the source links, DOI(s), or reference(s) you want checked.
2. Name the referencing style.
3. Ask Veyra to create or check the citation. If information cannot be verified, the package instructions place it in **“Cần bạn bổ sung”** with the missing information to provide.
4. Check the result against the original source, RMIT Library Easy Cite where applicable, and your course requirements.
5. For 10 or more links, the package describes an additional `.docx` export with real italics.

The package README includes these example prompts:

- `IEEE references for these links: …`
- `Check trích dẫn đoạn này giúp mình`

## Included styles

| Style | Package skill |
|---|---|
| RMIT Harvard | `rmit-harvard-reference` |
| APA 7th | `apa7-reference` |
| Chicago A (notes and bibliography) | `chicago-a-reference` |
| Chicago B (author-date) | `chicago-b-reference` |
| IEEE | `ieee-reference` |
| Vancouver | `vancouver-reference` |
| AGLC4 | `aglc4-reference` |

## Important limitations

Correct formatting does not guarantee that a source is reliable or that every citation detail is correct. Verify references against the original source and applicable style guidance. Follow your institution's rules for AI use and academic integrity.

The available package is for Claude. A ChatGPT-specific package has not been provided or verified.
