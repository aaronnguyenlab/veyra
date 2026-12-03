# Security and privacy

## Verified scope

The available artifact is the Claude plugin package `veyra-1.3.2-claude.plugin` in the unpublished draft release `v1.3.2`. The package contains skill instructions and a DOCX-generation script; it is not checked into this repository.

The skill instructions refer to looking up bibliographic information through public sources such as DOI links, Crossref, OpenAlex, publisher pages, and RMIT Library Easy Cite. The package does not document what user-provided content a host may send to those services, or how the host stores or retains prompts and outputs. No local-only, no-retention, or privacy guarantee is made here.

The included DOCX script builds a document from provided JSON and image files. Static inspection found no network or telemetry calls in that script. This is not a security audit of the host application or runtime behavior.

## Reporting and policy status

The package and repository do not specify a security reporting contact, response process, or supported-version policy. These details are pending confirmation by the repository owner; no contact or response-time promise is implied.

Do not include personal, confidential, or unpublished academic material when reporting an issue.
