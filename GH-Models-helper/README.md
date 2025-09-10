# GH Models Helper (MCP Server)

A lightweight Model Context Protocol (MCP) server that helps you discover available GitHub Models and compare their responses to the same prompt.

- Exposes a resource `models://available` showing models with metadata
- Provides tools to list models and compare model outputs
- Includes a prompt helper to craft comparison prompts

## Requirements

- Node.js 18+
- A GitHub Models API key in `GITHUB_TOKEN` (same key used for `https://models.inference.ai.azure.com`)

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create a `.env` file in the project root with:

```bash
GITHUB_TOKEN=your_github_models_api_key
```

3. Build the project:

```bash
npm run build
```

## Run

Start the server (stdio transport):

```bash
npm start
```

This server is designed to be launched by an MCP-compatible client (e.g., IDE extensions or tools that speak MCP over stdio). It will wait for the client connection on stdio and expose the resources/tools below.

## Resources

- `models://available`
  - **description**: List available language models with key metadata
  - **output**: Markdown text containing model `displayName`, `id`, `publisher`, `context_window`, and `summary`

## Tools

- `list_available_models`

  - **description**: Get a list of available language models
  - **params**:
    - `include_metadata` (boolean, default `false`): When `true`, returns full model objects and a publisher summary. When `false`, returns only `model_ids` and `count`.

- `compare_models`
  - **description**: Compare responses from different models for the same prompt
  - **params**:
    - `prompt` (string): The prompt to send to all models
    - `models` (string[]): List of model IDs to compare. Any IDs not present in the available models list are ignored. If none are valid, the tool returns an error plus the available model IDs
  - **notes**:
    - Makes real requests to `https://models.inference.ai.azure.com/v1/chat/completions` using `GITHUB_TOKEN`
    - Response shape includes `results` keyed by model ID and a `summary` with `models_compared` and `prompt`

## Prompt

- `compare_models_prompt`
  - **description**: Build a user message asking to compare how different models respond to a given prompt
  - **params**:
    - `prompt` (string): The prompt you want compared
    - `models` (optional, string): Comma-separated model IDs to request in the message

## How it works

- Model catalog lookup is fetched from the Azure ML asset gallery API (`https://api.catalog.azureml.ms/asset-gallery/v1.0/models`). Results are cached for 10 minutes to reduce network calls
- If the catalog request fails, a small built-in fallback list is used so the server stays usable
- Comparisons use the GitHub Models Chat Completions endpoint and require `GITHUB_TOKEN`

## Development

- Source: `src/index.ts`
- Build: `npm run build` (outputs to `dist/`)
- Start (built): `npm start`

## Example MCP client configuration (stdio)

If your MCP client supports configuring a stdio server, point it to:

- **command**: `node`
- **args**: `dist/index.js`
- **env**: include `GITHUB_TOKEN`

For local development without building every time, you can use a watcher like `ts-node` if preferred, but this repo ships a plain `tsc` build. If you add `ts-node`, remember to update scripts accordingly.

## License

MIT
