# Changelog

All notable changes to ErgoHub MCP are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-01

First release.

### Added

- MCP server exposing 29 ErgoHub platform operations as tools for clients, freelancers and administrators, and 2 prompts
- stdio and Streamable HTTP transports, with a configurable endpoint path and allowed hosts for tunnels and reverse proxies
- Stateful HTTP sessions and plain JSON replies by default (`MCP_STATELESS=1` opts out)
- Review, conversation, search and assistant-action tools matching the redesigned ErgoHub API
- `search_knowledge`, which answers rule and how-to questions from ErgoHub's policies, help articles and capability catalogue, limited to what the signed-in role may read
- A snapshot test that freezes the tool and prompt surface
- Dates and times shown in Greek time
- Docker image, smoke-test scripts and example client configurations
- Continuous integration on Python 3.10 to 3.12 and Dependabot updates

### Security

- The HTTP transport refuses to serve with credentials from the environment unless the shared-account demo mode is enabled explicitly

[1.0.0]: https://github.com/AnastasiaZervas/ergohub-mcp/releases/tag/v1.0.0
