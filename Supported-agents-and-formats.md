# Supported agents and formats

**Discover** means a saved session can appear in the browser automatically. **Import** means you supply an exported file. **Receiver setup** means `bridgy install` can configure the agent to retrieve another agent’s history. You can also paste copied Markdown into any client that accepts text.

| Agent or client | Discover local sessions | Explicit import | Receiver setup |
| --- | --- | --- | --- |
| Claude Code CLI | Claude project JSONL under `~/.claude/projects` | — | `~/.claude/CLAUDE.md` |
| Claude Code in VS Code or desktop | Sessions written to the same project store, with the client identified when recorded | — | Shared Claude Code instructions |
| Codex CLI | Rollout JSONL under `~/.codex/sessions` | — | `~/.codex/AGENTS.md` |
| Codex in VS Code | Rollouts written to the same sessions store | — | Shared Codex instructions |
| Gemini CLI | Session JSON or JSONL under `~/.gemini/tmp` | — | `~/.gemini/GEMINI.md` |
| GitHub Copilot CLI | Version 1 `events.jsonl` in `~/.copilot/session-state` | — | No |
| GitHub Copilot Chat in VS Code | No dedicated reader for the editor’s chat store | Markdown or text | No |
| Cline in VS Code | Version 1 metadata and matching messages files in `~/.cline/data/sessions`, verified with Cline 4.1.26 | — | No |
| OpenCode CLI | No native database reader | Compatible session JSON export, verified with OpenCode CLI 1.18.3 | No |
| Kilo Code | No native store reader | Compatible OpenCode-style session JSON | No |

A dash means the native log reader is the usual route. For a particular native log, use `bridgy tail <provider> --file <path>`. For instance, `bridgy tail codex --file "/path/to/rollout.jsonl"` reads that exact rollout. The provider names for native histories are `claude`, `codex`, `gemini`, `copilot`, and `cline`.

## Bring your own export

Preview an exported file with `bridgy import "/path/to/conversation.md"`. Bridgy accepts UTF-8 Markdown (`.md`, `.markdown`), plain text (`.txt`), and supported session JSON. Markdown and text display as a document. A JSON export needs a recognized session structure.

To include an export in this checkout’s session list, run `bridgy import "/path/to/conversation.md" --save --here` from the checkout. Bridgy remembers the file’s location, so keep the original file available.

For sample formats and the client versions used to verify them, see the [provider fixtures](../tests/fixtures/expansion/README.md).
