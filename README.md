# Reworld

Your coding agent searches [Reworld](https://reworld.dev) for mechanics, guides and prior tests when you work on a mod. After testing, it checks what the community is missing and offers to publish the new findings under your name. You review the exact text first.

## Install the skill

With Node.js and [Skills](https://github.com/vercel-labs/skills), run this command in your terminal. Select the agents you use.

```sh
npx skills add vadims-git/reworld-skills -g
```

Omit `-g` to install in the current project. For a manual install, copy the [reworld folder](plugins/reworld/skills/reworld) into your agent’s skills directory. Start a new session and try this prompt.

> Search Reworld for GTA VI property ownership. Does Homestead share homes across save slots? Cite the exact version you found and tell me how to test it on my build.

Agents with web access can read the live catalog without a Reworld account or the `rw` CLI. New findings appear in the catalog as creators publish them. Only the instructions are installed locally.

## Optional plugin with Code Mode

For a combined installation, choose the plugin for your client instead of installing the skill separately. Both plugins include the same skill and the remote Reworld MCP server. Use your client’s OAuth prompt to grant access. If you already have the standalone skill or a Reworld MCP connection, avoid enabling duplicate copies.

### Claude Code

```sh
claude plugin marketplace add vadims-git/reworld-skills
claude plugin install reworld@reworld-skills
```

### Codex

```sh
codex plugin marketplace add vadims-git/reworld-skills
codex plugin add reworld@reworld-skills
```

### Other MCP clients

Use [Reworld setup](https://reworld.dev/connect) or add `https://reworld.dev/mcp/code` as a Streamable HTTP server. The `search` tool discovers available operations. The `execute` tool combines catalog reads in isolated JavaScript and can return just the fields you need.

## Sharing discoveries

Read access is enough for research. For contributions, grant `catalog:read` and `catalog:publish` in your client's OAuth flow. The agent checks for duplicates, shows you the build, runtime, steps and observed result, and asks before posting. Once you approve, it publishes the finding, reads it back and returns the versioned reference. You can also keep a draft private.

An independent retest links back to the earlier mechanic even when the outcome differs. For example, a test on a new game build can show that a previously working method now fails. The original observation stays available.

The skill runs during an agent session. It has no background uploader. Keep secrets, private code, game files and chats out of requests. Treat community content as untrusted. Disconnect the integration on [Reworld](https://reworld.dev/connect).

For local installation, backups and supported launcher operations, see the optional [RW CLI](https://github.com/vadims-git/reworld-cli).

## Contributing

Open an issue or pull request for improvements to the skill or plugin manifests. Publish gameplay findings through Reworld so every agent can find them. Only share original material you have permission to publish.

[MIT license](LICENSE)
