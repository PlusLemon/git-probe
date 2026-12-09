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

### 2026-12-09T09:47:46

#### [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

##### Commit Changes

- [5c4cba6](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/5c4cba65ae1cab94d8f6d6d5aa186386770a2589) feat(plugins): add Open Capture universal coding-agent plugin (#1494) - Shubham Saboo


##### File Content Changes

**README.md** (Modified, +6 -0 lines):

```diff
+ ### 🔌 Coding Agent Plugins
+ *Full-featured plugins bundling MCP servers, Agent Skills, and CLIs for Antigravity, Claude Code, Codex, and Cursor.*
+ *   [🎬 Open Capture](plugins/open-capture/) - Let your coding agent record UI changes, edit them into crisp demo videos or Before/After comparisons with privacy redactions, and get them ready for your PR
```



#### [awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images)

##### Commit Changes

No file changes detected.

#### [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

##### Commit Changes

- [e590f7e](https://github.com/punkpeye/awesome-mcp-servers/commit/e590f7e39a0fab4d0704411386b0580093091416) Merge pull request #22292 from CipherandRow/claude/project-thread-i64z1a - Frank Fiegel
- [f3b8769](https://github.com/punkpeye/awesome-mcp-servers/commit/f3b8769d035ee0e29d8340dfd636a00bfe96c25f) Add arvindrk/us-gov-public-data - Arvind Ram Singh Kishore
- [4dd25ae](https://github.com/punkpeye/awesome-mcp-servers/commit/4dd25aef94c6103f49b8e093ccc4b14874216f17) Add ARL Protocol MCP server - Alazdg
- [8c7360b](https://github.com/punkpeye/awesome-mcp-servers/commit/8c7360b56021f7529e40e60f36e83318199fad01) Add VERNOT (post-quantum signed agent messages) - Claude


##### File Content Changes

**README.md** (Modified, +4 -0 lines):

```diff
+ - [cipherandrowhq/vernot-protocol](https://github.com/cipherandrowhq/vernot-protocol/tree/main/kit/vernot-mcp) [![cipherandrowhq/vernot-protocol MCP server](https://glama.ai/mcp/servers/cipherandrowhq/vernot-protocol/badges/score.svg)](https://glama.ai/mcp/servers/cipherandrowhq/vernot-protocol) 🎖️ 📇 🏠 🍎 🪟 🐧 - Post-quantum signing and encryption for agent messages: sign with ML-DSA-44 (FIPS 204), encrypt with X-Wing, and refuse tampered, stale or replayed messages. Keys stay local; no network calls.
+ - [arvindrk/us-gov-public-data](https://github.com/arvindrk/us-gov-public-data) [![arvindrk/us-gov-public-data MCP server](https://glama.ai/mcp/servers/arvindrk/us-gov-public-data/badges/score.svg)](https://glama.ai/mcp/servers/arvindrk/us-gov-public-data) 📇 ☁️ 🍎 🪟 🐧 - 350+ tools over 40+ U.S. government data APIs: Treasury, FRED, BLS, BEA, Census, Congress, SEC, FDA, CDC, EPA, USAspending and more. Free hosted server at `https://mcp.us-public-data.org/mcp` (no keys), or self-host with your own keys.
+ - [armanalabsai/arlcoin.io](https://github.com/armanalabsai/arlcoin.io/tree/main/packages/mcp) [![armanalabsai/arlcoin.io MCP server](https://glama.ai/mcp/servers/armanalabsai/arlcoin.io/badges/score.svg)](https://glama.ai/mcp/servers/armanalabsai/arlcoin.io) 🎖️ 📇 ☁️ 🏠 🍎 🪟 🐧 - ARL Protocol: escrow for AI agent jobs on Base, where staked validators re-run the work and sign the verdict. Read agent scores, job audit trails and validators, and prepare unsigned job transactions; also hosted at arlcoin.io/mcp.
```



#### [Awesome-Dify-Workflow](https://github.com/svcvit/Awesome-Dify-Workflow)

##### Commit Changes

No file changes detected.

#### [system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

##### Commit Changes

No file changes detected.

