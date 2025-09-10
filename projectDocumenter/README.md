automaticaly generated README with this MCP server :)

# ProjectDocumenter MCP Server

A Model Context Protocol (MCP) server that scans a target project and produces:

- `project.md`: a consolidated, code-focused snapshot of the repository (respecting .gitignore)
- A comprehensive `README.md` you can create/update based on the collected code
- Utilities to assess README quality

## Features

- Generate a code compendium (`project.md`) across many languages and config formats
- Respect `.gitignore` and Git-ignored files (plus always ignore `.git/` and `node_modules/`)
- Create or update `README.md`
- Provide resource URIs to fetch `project.md` and `README.md`
- Provide prompts to generate and assess README content

## Requirements

- Node.js 18+
- npm

## Installation

```bash
npm install
npm run build
```

## Running

- Start the server (stdio transport):

```bash
npm start
```

- For development (watch mode):

```bash
npm run dev
```

This server is intended to be loaded by an MCP client (e.g., MCP Inspector or a compatible IDE/agent). The server communicates over stdio.

## Tools

The server exposes the following tools:

- `mcp:generate-project-md`

  - **params**: `{ projectPath: string }`
  - **behavior**: Validates the path, ensures `project.md` is listed in `.gitignore`, scans the tree while respecting ignored paths, and writes `project.md` that contains fenced code blocks for each discovered file.
  - **returns**: Success text with file count, or an error message.

- `mcp:document-project`

  - **params**: `{ projectPath: string, updateExisting?: boolean = true }`
  - **behavior**: Performs the same collection as `generate-project-md`, writes/updates `project.md`, then ensures a `README.md` exists. If `updateExisting` is false and a README already exists, it does not overwrite.
  - **returns**: A status summary describing created/updated files.

- `mcp:update-readme`

  - **params**: `{ projectPath: string, content: string }`
  - **behavior**: Writes the provided content to `README.md` in the target path.
  - **returns**: Success or error text.

- `mcp:assess-readme-quality`
  - **params**: `{ projectPath: string }`
  - **behavior**: Reads `README.md` and returns a brief status including length. Intended to be paired with the `assess-readme` prompt for a qualitative review.
  - **returns**: Status text or an error if README is missing.

## Resources

- `project-md://{projectPath}`: Returns the content of `project.md` if it exists.
- `readme://{projectPath}`: Returns the content of `README.md` if it exists.

## Prompts

- `generate-readme`
  - Instructs the model to read `project.md` and craft a modern README including: title/description, installation, usage, API docs, structure, tech stack, license, and contributing.
- `assess-readme`
  - Instructs the model to evaluate the current README against clarity, completeness, structure, accuracy, usefulness, installation/usage, and modern documentation standards.

## How it works

- The server inspects Git ignored paths via `git ls-files --ignored --exclude-standard --others` and parses `.gitignore` for direct directory entries.
- Always ignores `.git/` and `node_modules/`.
- Recursively collects files that match a curated extension allowlist (web, backend, config, docs, scripts, etc.).
- Writes `project.md` with sorted sections per file using language-tagged code fences.

## Supported file types (selected)

- Web: `.html`, `.css`, `.js`, `.jsx`, `.ts`, `.tsx`, `.vue`, `.svelte`
- Backend: `.py`, `.java`, `.rb`, `.php`, `.go`, `.rs`, `.c`, `.cpp`, `.cs`, `.h`, `.hpp`
- Config/Data: `.json`, `.yml`, `.yaml`, `.toml`, `.ini`, `.xml`, `.env`
- Other: `.md`, `.sh`, `.bat`, `.ps1`, `.sql`, `.graphql`

## Example (MCP Inspector)

A convenience script `test-server.sh` builds the project, creates a temporary sample project (unless you pass a directory path), and launches the MCP Inspector against the built server:

```bash
./test-server.sh                 # uses a temp sample project
./test-server.sh /absolute/path  # uses your project directory
```

Then, in the Inspector UI:

- Use the `generate-project-md` tool with `projectPath` set to the directory under test
- Optionally invoke `document-project`
- Use the `project-md` resource to read the collected code
- Run the `generate-readme` prompt to draft a README
- Use `update-readme` to write the README back to disk

## Configuration

- See `tsconfig.json` for TypeScript settings
- Build output is written to `dist/`

## Development

- TypeScript sources are in `src/`
- Build with `npm run build`
- Start built server with `npm start`
- Watch mode with `npm run dev`

## License

MIT
