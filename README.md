# Alexein AI for Grok Build

Long-term memory for Grok Build. Grok searches what you have told it before it answers, and saves what it learns as you work. The memory is shared with every other AI tool you connect to Alexein, so a preference you mention in ChatGPT or Claude is already known here.

## Install

In Grok Build, open the plugin marketplace and install **alexein**. The first time Grok uses a memory tool, your browser opens to sign in to Alexein. There is no key to paste and nothing runs on your machine.

New to Alexein? Sign up free at [memory.alexein.ai](https://memory.alexein.ai). No card needed.

## What's inside

| Part | What it does |
|---|---|
| `.mcp.json` | Connects to the hosted Alexein MCP server, `https://api.alexein.ai/v1/mcp`, over HTTP with OAuth sign-in. |
| `skills/memory` | Tells Grok when to search memory before it answers, which tool reads what, and what to save. |

There are no hooks, scripts or local commands.

## Tools

`memory_search`, `memory_open`, `memory_subject`, `memory_latest`, `memory_pending`, `memory_summary`, `memory_how_they_work`, `memory_feedback` and `memory_add`.

## Privacy and control

Everything saved can be seen and erased in the Alexein app, under My memory. Read the [privacy policy](https://alexein.ai/legal/privacy) and [terms](https://alexein.ai/legal/terms).

## Support

[Docs](https://docs.alexein.ai/mcp) · [Troubleshooting](https://docs.alexein.ai/mcp/troubleshooting) · zainali@alexein.ai

## License

MIT
