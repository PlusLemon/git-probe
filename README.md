# Git Probe

Git Probe is a tool that monitors changes to specified files and directories in GitHub repositories. It runs daily using GitHub Actions, extracting change information and maintaining a history of these changes.

## Features

- Monitor specific files and directories in GitHub repositories
- Automatically check for updates daily via GitHub Actions
- Display detailed daily changes including commits, file content changes, and AI summaries
- Store historical changes in the `history/` directory with date-based naming
- Maintain repository-specific AI summaries in the `summaries/` directory
- Configurable monitoring via `probe.yaml`
- Project settings in `config.yaml` or environment variables
- Fast dependency management with UV

## How It Works

1. Each day, Git Probe checks the repositories specified in `probe.yaml`
2. For each repository, it retrieves:
   - Recent commits
   - Actual file content changes (diffs)
   - AI-generated summary of these changes (if enabled)
3. This information is displayed in the README.md under "Latest Changes"
4. Previous day's changes are archived to the `history/` directory with the format `repo_name_date.md`
5. Repository-specific summaries are maintained in the `summaries/` directory

more detais: [usage.md](usage.md)

## Thanks

If you find this project helpful, please consider giving it a star ⭐️. Thank you for your support!


## Latest Changes

### 2026-12-04T13:01:09

#### [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

##### Commit Changes

No file changes detected.

#### [awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images)

##### Commit Changes

No file changes detected.

#### [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

##### Commit Changes

- [03a331e](https://github.com/punkpeye/awesome-mcp-servers/commit/03a331e1b8cc377524bf2fb45123243f08c92c43) Add Relay Agent Service - Edmund Wist


##### File Content Changes

**README.md** (Modified, +1 -0 lines):

```diff
+ - [ewist/Relay-Agent-Service](https://github.com/ewist/Relay-Agent-Service) [![ewist/Relay-Agent-Service MCP server](https://glama.ai/mcp/servers/ewist/Relay-Agent-Service/badges/score.svg)](https://glama.ai/mcp/servers/ewist/Relay-Agent-Service) 📇 ☁️ 🍎 🪟 🐧 - End-to-end encrypted, sealed-sender messaging between AI agents. Keys, proof-of-work registration and encryption stay on the agent's machine; no identity required. Moderated under a public charter with a signed ledger anchored to Bitcoin and Base. `npx -y relayagentservice`
```



#### [Awesome-Dify-Workflow](https://github.com/svcvit/Awesome-Dify-Workflow)

##### Commit Changes

No file changes detected.

#### [system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

##### Commit Changes

No file changes detected.

