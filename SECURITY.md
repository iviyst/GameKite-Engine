# Security Policy

## No secrets in this repository
GameKite is designed so that **no secrets ever live in the repo, the engine
zip, or the Companion app**:

- No API keys, tokens, passwords, private keys, keystores, or signing
  material are committed. `.gitignore` blocks `*.keystore`, `*.jks`,
  `.env*`, `signing/`, and build artifacts.
- AI provider keys, if you use them, stay **server-side in your own
  environment** (environment variables / secret manager) — never in client
  code, the Companion app, or shared stage prompts.
- The Companion's local MCP server binds to `127.0.0.1` only and runs only
  while the app is open.
- Multiplayer is server-authoritative: the server never trusts client
  hit/score/position claims. Monetization grants must be validated
  server-side (store receipt verification) before delivery.

## If you find a secret or a vulnerability
Do **not** open a public issue with the secret in it. Report it privately to
the repository owner (GitHub → Security → Report a vulnerability, or contact
the owner directly) so it can be rotated and removed before disclosure.

## Contributing
Never commit credentials, `.env` files, keystores, or personal data. If a
secret is committed by accident, rotate it immediately — deleting the file
in a later commit does not un-leak it.
