# Kviria

Location infrastructure for AI to search and reason over places across the United States.

Kviria gives AI agents structured street-level geographic facts through three read-only tools over HTTP and remote MCP (`https://api.kviria.com/mcp`, `3.2.0`): single-place and multi-turn spatial lookup (`kviria`), neighborhood profiling, visible landmarks, sightlines, and side-by-side comparison (`kviria_profile`), and multi-stop grounding, walking sequences, and fair meeting points (`kviria_batch`). Free to use with no API key or signup required (`600` credits/day, `60` requests/min per network, no credit card required).

- [kviria.com](https://kviria.com): live demo and overview
- [kviria.com/setup.md](https://kviria.com/setup.md): plain-text onboarding guide for voice, web, MCP, and HTTP agents
- [docs.kviria.com](https://docs.kviria.com): quickstart, MCP setup, API reference, and limits
- [api.kviria.com/mcp/server-card](https://api.kviria.com/mcp/server-card): machine-readable MCP server card
- [Docs repository](https://github.com/Kviria/docs): documentation source
- [@kviria/isovist](https://github.com/Kviria/isovist): zero-dependency 2D dual-range isovist and 2.5D skyline visibility engine in TypeScript

Questions or security reports: hello@kviria.com
