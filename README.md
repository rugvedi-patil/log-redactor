# Log Redactor

> Defensive security utility for reducing accidental disclosure in structured application logs.

[Live demo](https://log-redactor.vercel.app/) · [Portfolio case study](https://rugvedi-portfolio.vercel.app/projects/log-redactor)

## Overview
Application logs can expose credentials and personal data during debugging or incident investigation. Log Redactor masks recognized sensitive values while preserving useful diagnostic context.

## Technology stack
| Layer | Technology |
|---|---|
| Redaction engine | Python standard library |
| Interface | HTML, CSS, JavaScript |
| Input | Structured JSON / JSON Lines |
| Delivery | CLI, local HTTP interface, Vercel-hosted API |

## Architecture
```mermaid
flowchart LR
 A[Structured logs] --> B[Validate records]
 B --> C[Recursive detection]
 C --> D[Mask sensitive values]
 D --> E[Review and export]
```

## Capabilities
- Recursive matching of normalized sensitive field names.
- Inline bearer-token and email-address detection.
- Preserve request identifiers, status codes and retry context.
- Review redaction counts by category.
- Export sanitized output in supported formats.

## Development validation
The previously tested development implementation passed 18 automated unit tests. A fictional two-record sample produced five redactions across four categories. These are historical development results, not a fresh test run against this repository.

## Repository status
The current main branch contains documentation only. The live demonstration and portfolio describe the developed implementation; source files and reproducible local setup instructions are not currently available in this repository.

## Security limitations
Rule-based detection cannot guarantee anonymization or detect every secret. The hosted demonstration sends input to an API; use fictional or non-confidential data. Confidential logs should be processed locally using a trusted implementation.

## Development
Independent project focused on practical data protection and preserving investigation context.
