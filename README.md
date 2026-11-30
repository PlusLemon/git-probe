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

### 2026-11-30T06:20:21

#### [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

##### Commit Changes

- [54204d3](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/54204d33c219033ae0c6ce6bb4f6d78f137a039b) docs(excaliflow): simplify README to two host-agnostic usage options - ci


##### File Content Changes

**README.md** (Modified, +2 -2 lines):

```diff
- *   [✏️ ExcaliFlow - Hand-Drawn Diagrams with Live Animated Flows & MCP App](advanced_llm_apps/excaliflow/) - Sketch system architectures and AI agent workflows with live animated arrows, SVG/video export, and an interactive MCP App (inline chat, side pane, and full-page sidebar)
- *   [✏️ ExcaliFlow MCP App](advanced_llm_apps/excaliflow/) - Interactive hand-drawn animated architecture diagrams rendered directly in chat, side pane, and sidebar over MCP Apps
+ *   [✏️ ExcaliFlow - Hand-Drawn Diagrams with Live Animated Flows & MCP App](advanced_llm_apps/excaliflow/) - Sketch system architectures and AI agent workflows as a standalone studio or an interactive MCP App for MCP Apps–compatible clients
+ *   [✏️ ExcaliFlow MCP App](advanced_llm_apps/excaliflow/) - Interactive hand-drawn animated architecture diagrams rendered directly inside any MCP Apps–compatible client (Claude, ChatGPT, Antigravity, VS Code, etc.)
```



#### [awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images)

##### Commit Changes

No file changes detected.

#### [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

##### Commit Changes

No file changes detected.

#### [Awesome-Dify-Workflow](https://github.com/svcvit/Awesome-Dify-Workflow)

##### Commit Changes

No file changes detected.

#### [system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

##### Commit Changes

No file changes detected.

