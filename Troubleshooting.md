# Troubleshooting handoffs

## My session is missing

Open `bridgy` in the checkout where the source agent worked and press `r` to refresh. From the session list, press `g` to browse all workspaces. If the conversation appears there, check its workspace. A session with missing workspace metadata can appear in the global list even when Bridgy can’t place it in a specific checkout.

If it’s missing from both views, press `d` for the provider’s store path and read errors. Run `bridgy doctor` to check agent detection, instruction setup, and whether the latest discovered log is readable. A missing handoff protocol affects automatic retrieval; browsing local history works before setup. Check that your client writes a [supported format](Supported-agents-and-formats.md).

## I see two sessions from the same agent

Each row represents a conversation. Two Codex rows labeled `vscode`, for example, can be two separate chats in the same extension. Compare their titles and recency, then preview the messages. Use `c` or `e` on the row you want to transfer that exact conversation.

## I’m in a different worktree

Bridgy groups subdirectories under their nearest Git checkout. A linked worktree has its own checkout, even when it shares a repository with your current one. Point the browser at the directory where the agent worked:

```sh
bridgy --workspace "/path/to/original-worktree"
```

To retrieve just the latest Claude conversation from that checkout, run `bridgy tail claude --workspace "/path/to/original-worktree"`. Outside Git, Bridgy scopes the list to the working directory.

## My agent ran in WSL, over SSH, or in a dev container

Run `bridgy` inside the environment where the source agent saved its history. Press `e` to export the selected conversation to Markdown. Copy that file to the receiving environment, or save it to a shared directory. There, open it with `bridgy import "/path/to/handoff.md"`, or give the Markdown directly to the receiving agent.

## The browser finds the chat, but the receiving agent doesn’t

From the receiving agent’s terminal, run `bridgy --version` and then `bridgy tail claude` (use the source provider’s name). If the expected messages appear, run `bridgy status` to check the receiver’s instruction setup. For a supported receiver, run `bridgy install` for initial setup or `bridgy sync` to reapply an existing protocol, then start a fresh agent session. For manual transfer, follow [Choose an older conversation](Your-first-handoff.md#choose-an-older-conversation).
