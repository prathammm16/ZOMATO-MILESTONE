# Security Policy

## Reporting a vulnerability

Please do not publish exploitable details, credentials, API keys, or personal information in a public issue.

Use GitHub private vulnerability reporting for this repository if it is enabled. Otherwise, contact the maintainer privately through their GitHub profile. Include a concise description, impact, safe reproduction steps, and affected versions; remove secrets from all evidence.

## Secret handling

- Store API keys in local environment variables.
- Never commit populated `.env` files, tokens, or service credentials.
- Rotate any credential that may have been exposed.
