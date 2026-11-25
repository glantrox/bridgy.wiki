# Your first handoff

Suppose you start in Claude Code and want Codex to finish the work. For this walkthrough, use a Git checkout you can open in both agents and [install the Bridgy command](../README.md#install-bridgy). [Watch the Bridgy demo](https://github.com/user-attachments/assets/5ccad24f-fbd5-4ed1-9ccb-3f29205e9895)

1. **Start a recognizable task in Claude Code.** From the checkout, ask: “Find where the CLI defines its version flag and suggest a test for it. Leave the files as they are.” Wait for Claude’s answer.
2. **Check the conversation.** In a terminal in the same checkout, run `bridgy`. Highlight the Claude session and look for your request and Claude’s answer. On a narrow terminal, press `Enter` to preview and `Esc` to return. Press `q` to quit.
3. **Enable handoffs once.** Run `bridgy install`. This adds the handoff instructions to detected, supported agents. If setup is already complete, skip this step.
4. **Open a fresh Codex session in the same checkout.** Ask: “Pick up where I left off in Claude. Tell me which test Claude suggested, then implement it.” Codex needs shell access to run `bridgy tail claude -n 40`.

You’ll know the handoff worked when Codex can name the suggested test from Claude’s answer. To see what Codex can retrieve, run `bridgy tail claude -n 40` yourself. It selects the most recently active Claude session in this checkout and returns up to 40 recent user and assistant messages within the default 48 KiB text limit.

## Choose an older conversation

Open `bridgy`, select the exact session, and check the preview. Press `c` to copy its Markdown and paste it into the receiving agent, or press `e` to choose an export path. Selecting a row controls copy and export. A later `bridgy tail claude` still selects the newest matching session.

If the expected conversation doesn’t appear, see [Troubleshooting](Troubleshooting.md).
