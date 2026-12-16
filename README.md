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

### 2026-12-16T11:02:56

#### [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

##### Commit Changes

No file changes detected.

#### [awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images)

##### Commit Changes

No file changes detected.

#### [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

##### Commit Changes

- [6438e2c](https://github.com/punkpeye/awesome-mcp-servers/commit/6438e2c22786c171bbfe2943d6911d0c2bd70549) Merge pull request #23257 from sbanthia92/patch-1 - Frank Fiegel
- [0e7b51c](https://github.com/punkpeye/awesome-mcp-servers/commit/0e7b51c0304e7bc829b79f3895968822246f90a0) Add poolpro-mcp - andronaft
- [5b8ae19](https://github.com/punkpeye/awesome-mcp-servers/commit/5b8ae195a657ec6566d68eb961bc1b84c1a9565d) Add Second Read - sbanthia92


##### File Content Changes

**README.md** (Modified, +3 -0 lines):

```diff
+ - [sbanthia92/second-read](https://github.com/sbanthia92/second-read) [![sbanthia92/second-read MCP server](https://glama.ai/mcp/servers/sbanthia92/second-read/badges/score.svg)](https://glama.ai/mcp/servers/sbanthia92/second-read) 🐍 🏠 🍎 🪟 🐧 - Reviews a draft like a careful editor: fact-checks each claim against the web with cited sources, builds the strongest counter-case, copy edits and flags unoriginal lines. Runs locally on your own Anthropic key.
+ - [andronaft/poolpro-mcp](https://github.com/andronaft/poolpro-mcp) [![andronaft/poolpro-mcp MCP server](https://glama.ai/mcp/servers/andronaft/poolpro-mcp/badges/score.svg)](https://glama.ai/mcp/servers/andronaft/poolpro-mcp) 🐍 🏠 🍎 🪟 🐧 - Pool chemistry from a water test: doses of chlorine, acid, soda ash, baking soda, calcium, stabilizer and salt for the strength on your label, free chlorine targets by CYA, CSI and LSI water balance, and pool volume from its shape.
```



#### [Awesome-Dify-Workflow](https://github.com/svcvit/Awesome-Dify-Workflow)

##### Commit Changes

No file changes detected.

#### [system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

##### Commit Changes

No file changes detected.

