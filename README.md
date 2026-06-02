# cli-manager-mcp

A [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server that lets an
AI assistant (e.g. Claude) manage interactive CLI terminal sessions and multi-service
project architectures. It spawns real pseudo-terminals via `node-pty`, runs commands,
captures and detects output, and orchestrates project definitions described in JSON
config files.

## What it provides

The server exposes MCP tools over stdio, including:

- **Terminal sessions:** `create_terminal`, `execute_command`, `send_input`,
  `get_terminal_output`, `list_terminals`, `close_terminal`,
  `open_terminal_window(s)`
- **Project orchestration:** `load_project`, `list_projects`, `get_project_info`,
  `setup_project`, `start_project`, `stop_project`, `execute_project_command`,
  `execute_service_command`, `check_dependencies`

Project architectures are defined as JSON (see the `config/` directory for examples
such as monorepo, microservices, and single-app layouts).

## Tech stack

- TypeScript (compiled to `dist/` with `tsc`)
- `@modelcontextprotocol/sdk` (MCP server, stdio transport)
- `node-pty` for real terminal sessions
- `zod` for tool argument validation
- `uuid` for session IDs

Requires Node.js >= 18.

## Install / build

```bash
npm install      # runs the build via the "prepare" script
# or build manually:
npm run build    # tsc -> dist/index.js
```

`install.sh` is a convenience installer that checks Node, installs deps, and builds.

## Usage

Run as an MCP stdio server:

```bash
npm start        # node dist/index.js
```

Register it with an MCP client (e.g. Claude Desktop) pointing the command at
`node /absolute/path/to/dist/index.js`. See `docs/QUICK_START.md` and
`docs/USAGE_EXAMPLES.md` for client configuration and examples.

## Scripts

- `npm run build` – compile TypeScript to `dist/`
- `npm run dev` – compile in watch mode
- `npm start` – run the built server

## Repository structure

```text
src/      # MCP server implementation (index.ts)
config/   # Example project architecture definitions (JSON)
docs/     # Architecture, quick start, usage examples, roadmap
```
