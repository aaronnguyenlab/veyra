# QA and testing

The package archive contains two human-readable QA documents:

- `tests/test-cases.md` records 26 cases, `TC-01` through `TC-26`, with inputs, expected outcomes, and errors to catch across the seven styles and DOCX export.
- `tests/easy-cite-tabs.md` records a styleguide/tab mapping for the seven styles. The file identifies its source as RMIT Easy Cite HTML dated 2026-12-01.

These are documented test cases and reference notes, not an executable automated test suite. The inspected package contains no test runner or recorded run results. The package README says to rerun cases after changing a skill; no runnable test command is documented.

Do not describe the cases as passing unless they have actually been run and their results recorded. No product tests were run for the documentation changes in this repository.
