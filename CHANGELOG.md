# Changelog

## [v0.3.0](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.3.0) - 2026-12-17

### Changed
- Restrict `safety_tolerance` to integers `0` through `2` (default `2`) across generation and editing in the embedded MCP contract.
  Migration: Use an integer from `0` to `2` or omit `safety_tolerance`.


## [v0.2.3](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.2.3) - 2026-11-30

### Changed
- Use the shared Zod 4 schema builder from MCP core and remove the unused direct Zod dependency from this model server manifest. MCP core requires Zod 4.6.6 or newer. Zod 3.x has no patch for GHSA-mrhx-c7xc-m3w5.


## [v0.2.2](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.2.2) - 2026-10-22

### Fixed
- Upgrade @modelcontextprotocol/sdk to ^1.32.1 to address security advisories.


## [v0.2.1](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.2.1) - 2026-10-15

### Fixed
- Generate historical task lookup routes independently of callable model metadata.


## [v0.2.0](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.2.0) - 2026-09-30

### Changed
- Send tool arguments to the service without local model, enum, range, required-field, or cross-field validation. Tool descriptions still list declared types and known values.
  Migration: Invalid arguments now return the service's error, including its message, instead of a local tool-input rejection.


## [v0.1.13](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.13) - 2026-09-16

### Changed
- Regenerate the server from the shared MCP core so tool routing matches the published public path of each action.


## [v0.1.12](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.12) - 2026-07-31

### Changed
- Resolve MCP prices from the RunAPI Price Schedule API instead of embedded package data.


## [v0.1.11](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.11) - 2026-07-28

### Fixed
- Correct generated pricing metadata so Flux Kontext tools use the current published price schedule.


## [v0.1.10](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.10) - 2026-07-28

### Fixed
- Keep generated Flux Kontext MCP server files synchronized with the current release artifact.


## [v0.1.9](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.9) - 2026-07-08

### Fixed
- Publish corrected MCP runtime metadata for the login release.

## [v0.1.8](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.8) - 2026-07-08

### Changed
- Publish MCP login onboarding, optional API key metadata, and the updated core dependency.

## [v0.1.7](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.7) - 2026-07-08

### Changed
- Publish the v0.1.7 Flux Kontext MCP package.

## [v0.1.6](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.6) - 2026-06-24

### Changed
- Publish MCP server v0.1.6.
- Pin the package to @runapi.ai/mcp-core v0.1.3.
- Refresh package and MCP Registry metadata for this release.

## [v0.1.5](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.5) - 2026-06-24

### Changed
- Refresh public README metadata for the focused Flux Kontext MCP package.

### Fixed
- Correct the GitHub repository badge URL so package README badges render cleanly on npm and GitHub.

## [v0.1.4](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.4) - 2026-06-24

### Changed
- Refresh the public README with focused install paths, model links, and agent prompt examples.
- Update npm and GitHub metadata for developer discovery.
- Keep server.json and packaged contract/pricing data aligned with the release artifact.

## [v0.1.3](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.3) - 2026-06-24

### Changed
- Distinct per-line README, npm keywords/description, and GitHub topics for Flux Kontext so the package is discoverable on its own name and capabilities. No tool, schema, or behavior changes.

## [v0.1.2](https://github.com/runapi-ai/flux-kontext-mcp/releases/tag/v0.1.2) - 2026-06-23

### Changed
- Pin `@runapi.ai/mcp-core` to 0.1.1. No tool or behavior changes.
