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

### 2026-12-03T23:52:35

#### [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

##### Commit Changes

No file changes detected.

#### [awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images)

##### Commit Changes

No file changes detected.

#### [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

##### Commit Changes

- [03a331e](https://github.com/punkpeye/awesome-mcp-servers/commit/03a331e1b8cc377524bf2fb45123243f08c92c43) Add Relay Agent Service - Edmund Wist
- [7db4a75](https://github.com/punkpeye/awesome-mcp-servers/commit/7db4a75b061413bd95bf4c218e64d556dd5472d8) Merge pull request #21527 from DoodleBears/add-moga - Frank Fiegel


##### File Content Changes

**README.md** (Modified, +2 -0 lines):

```diff
+ - [ewist/Relay-Agent-Service](https://github.com/ewist/Relay-Agent-Service) [![ewist/Relay-Agent-Service MCP server](https://glama.ai/mcp/servers/ewist/Relay-Agent-Service/badges/score.svg)](https://glama.ai/mcp/servers/ewist/Relay-Agent-Service) 📇 ☁️ 🍎 🪟 🐧 - End-to-end encrypted, sealed-sender messaging between AI agents. Keys, proof-of-work registration and encryption stay on the agent's machine; no identity required. Moderated under a public charter with a signed ledger anchored to Bitcoin and Base. `npx -y relayagentservice`
+ - [HumanHarness/MOGA](https://github.com/HumanHarness/MOGA) [![HumanHarness/MOGA MCP server](https://glama.ai/mcp/servers/HumanHarness/MOGA/badges/score.svg)](https://glama.ai/mcp/servers/HumanHarness/MOGA) 📇 🏠 🍎 🪟 🐧 - Motion graphics videos made by agents: find footage, write compositions, lint them against taste rules learned from your feedback, and render MP4s; rendered frames come back as images.
```



#### [Awesome-Dify-Workflow](https://github.com/svcvit/Awesome-Dify-Workflow)

##### Commit Changes

No file changes detected.

#### [system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

##### Commit Changes

No file changes detected.

