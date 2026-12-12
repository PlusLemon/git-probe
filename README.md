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

### 2026-12-12T13:45:16

#### [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

##### Commit Changes

- [5c9b438](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/5c9b438326542bebabdfbd8ed7531af83a052eb3) Merge pull request #1270 from ruijiezh67/add-notary-skill - Shubham Saboo


##### File Content Changes

**README.md** (Modified, +1 -0 lines):

```diff
+ *   [🧾 Notary](agent_skills/notary/) - Makes your agent show a checkable receipt for every number it reports, so a stale or invented figure never reaches your summary
```



#### [awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images)

##### Commit Changes

No file changes detected.

#### [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

##### Commit Changes

- [85aa8f4](https://github.com/punkpeye/awesome-mcp-servers/commit/85aa8f4b0b86892187998ea705d202d3a5506534) Add doc2schema to the awesome MCP servers list - Veritas Inc


##### File Content Changes

**README.md** (Modified, +1 -0 lines):

```diff
+ - [shadow1x88/doc2schema](https://github.com/shadow1x88/doc2schema) [![shadow1x88/doc2schema MCP server](https://glama.ai/mcp/servers/shadow1x88/doc2schema/badges/score.svg)](https://glama.ai/mcp/servers/shadow1x88/doc2schema) 🐍 🏠 🍎 🪟 🐧 - Extract schema-valid JSON from messy documents with per-field confidence and source citations; absent fields return null instead of being invented.
```



#### [Awesome-Dify-Workflow](https://github.com/svcvit/Awesome-Dify-Workflow)

##### Commit Changes

No file changes detected.

#### [system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

##### Commit Changes

No file changes detected.

