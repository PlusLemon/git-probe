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

### 2026-12-24T04:57:44

#### [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

##### Commit Changes

- [65526f1](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/65526f1297a105b456833fc12ef3bcd3135b9801) List ExcaliFlow Live under Standalone Apps and clarify how AI agents connect - ci
- [62e285d](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/62e285dfe621cdfa0e5c43fe6333787039804902) Feature ExcaliFlow Live once with a voice-first banner and a shared canvas guide - ci
- [7d2ea4f](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/7d2ea4fc4b386f01eb2801050187d5d108311fd2) Add ExcaliFlow Live voice-controlled whiteboard app (Gemini Live 1) - ci


##### File Content Changes

**README.md** (Modified, +6 -7 lines):

```diff
- *   [🎨 ExcaliFlow Live](voice_ai_agents/excaliflow_live/) - Describe a system and Gemini Live draws it. Edit by voice or by hand, record a walkthrough, or connect via MCP.
- <a href="voice_ai_agents/excaliflow_live/"><img src="docs/gallery/adaptive/excaliflow.svg" alt="Talk through a system to sketch, route arrows, and animate how data moves through it"></a><br>
- *   [✏️ ExcaliFlow - Hand-Drawn Diagrams with Live Animated Flows & MCP App](advanced_llm_apps/excaliflow/) - Sketch system architectures and AI agent workflows as a standalone studio or an interactive MCP App for MCP Apps–compatible clients
- *   [🎨 ExcaliFlow Live](voice_ai_agents/excaliflow_live/) - Voice-controlled ExcaliFlow whiteboard on Gemini Live 1 that sketches, edits, routes arrows, and records narrated walkthroughs
- *   [✏️ ExcaliFlow MCP App](advanced_llm_apps/excaliflow/) - Draw and animate architecture diagrams directly inside your AI assistant.
- <a href="advanced_llm_apps/excaliflow/"><img src="docs/gallery/adaptive/excaliflow.svg" alt="Sketch a system and animate how data moves through it"></a><br>
- <a href="advanced_llm_apps/excaliflow/"><sub><b>ExcaliFlow</b></sub></a>
+ *   [🎨 ExcaliFlow Live](voice_ai_agents/excaliflow_live/) - Talk through a system and Gemini Live draws it. Edit by hand or connect AI agents via MCP.
+ <a href="voice_ai_agents/excaliflow_live/"><img src="docs/gallery/adaptive/excaliflow.svg" alt="ExcaliFlow Live turns your voice into an editable diagram"></a><br>
+ *   [🎨 ExcaliFlow Live](voice_ai_agents/excaliflow_live/) - Describe a system and Gemini Live draws it. Edit by voice or by hand, record a walkthrough, or connect via MCP.
+ <a href="voice_ai_agents/excaliflow_live/"><img src="docs/gallery/adaptive/excaliflow.svg" alt="Talk through a system to sketch, route arrows, and animate how data moves through it"></a><br>
+ <a href="voice_ai_agents/excaliflow_live/"><sub><b>ExcaliFlow Live</b></sub></a>
+ *   [🎨 ExcaliFlow Live](voice_ai_agents/excaliflow_live/) - Voice-controlled ExcaliFlow whiteboard on Gemini Live 1 that sketches, edits, routes arrows, and records narrated walkthroughs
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

