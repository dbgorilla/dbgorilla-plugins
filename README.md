# DBGorilla for Claude Code, Cursor and Gemini CLI

DBGorilla gives your coding agent evidence from your data infrastructure
instead of guesses: topology, workload, session activity and blocking, query
plans, past investigations and recommendations, and what-if tests on an
isolated clone.

This repository connects your agent to DBGorilla's hosted MCP server at
`https://app.dbgorilla.com/mcp/readonly`, a read-only set of tools. Every tool
in it is marked read-only. It also adds a short skill that tells the agent which
tool to call for slow queries, blocking, schema changes and what-if tests.

## Requirements

A DBGorilla account with at least one database connected. The Free plan works:
https://app.dbgorilla.com/signup

## Claude Code

```sh
claude plugin marketplace add dbgorilla/dbgorilla-plugins
claude plugin install dbgorilla@dbgorilla
```

Sign in once: run `/mcp` in Claude Code, pick `plugin:dbgorilla:dbgorilla` and
choose Authenticate. A browser opens on the DBGorilla sign-in page.

## Cursor

Install DBGorilla from the Cursor marketplace. The first time the agent uses
it, Cursor asks you to sign in: a browser opens on the DBGorilla sign-in page.

## Gemini CLI

```sh
gemini extensions install https://github.com/dbgorilla/dbgorilla-plugins
```

Sign in once: start `gemini` and run `/mcp auth dbgorilla`. Gemini CLI loads
MCP servers only in a trusted folder, so trust the folder when it asks.

## Any other MCP client

Use `https://app.dbgorilla.com/mcp/readonly` as a remote (Streamable HTTP)
server. Setup for each client:
https://www.dbgorilla.com/docs/integrations/mcp-client/

## Security and data handling

No key or password is stored in this repository. See
https://www.dbgorilla.com/docs/security/faq/ and
https://www.dbgorilla.com/legal/privacy.

## Support

https://www.dbgorilla.com/contact-support

## Licence

MIT. See `LICENSE`.
