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

### 2026-12-22T05:39:21

#### [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

##### Commit Changes

- [a49df61](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/a49df61acd22c388b0af8b52deffea8cc48ba4e1) List AI Agent Governance, AI Negotiation Battle Simulator and Multimodal Video Moment Finder in the README - Shubhamsaboo
- [9144204](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/91442040c50ad661d6e6792191f6a31424d2b7b4) Repair project setup instructions, update Mixture of Agents and prevent duplicate banners in translations - Shubhamsaboo
- [bc73aa1](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/bc73aa140b67b8b00a843cacf740db75ae82091f) Match README banners to GitHub's theme when browser preferences differ - Shubhamsaboo
- [4c628d5](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/4c628d532747da27d7e349b8e878e1f16fbfa6d4) Refresh the README and add theme-aware project banners - Shubhamsaboo
- [7640041](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/7640041600463806fa9939d8bff117371350f3a2) Refresh the Google ADK and OpenAI Agents SDK crash course descriptions - Shubham Saboo
- [f32c898](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/f32c898633cd00524c8793c274a75bca88d04466) Remove LLM Optimization Tools and LLM Fine-tuning from the catalog and repository - Shubham Saboo
- [0d24d62](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/0d24d62e55ae47e2f00f1eb3c6387a359cab7ff9) Remove the Chat with X category and its seven projects - Shubham Saboo
- [e219791](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/e21979154163f2638ee985dc6003a105ce0680ad) Remove the LLM Apps with Memory category and its seven projects - Shubham Saboo
- [ed07e0a](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/ed07e0a9380fbcaa899c7a041ec4d93789041ca6) Curate RAG tutorials, list Qwen 3 and retire the GPT CI job - Shubham Saboo
- [b3f91b8](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/b3f91b8ac511d5cf6a6cb4969fcffb80adae0669) Retire four MCP projects and refresh the MCP AI Agents section - Shubham Saboo


##### File Content Changes

**README.md** (Modified, +88 -139 lines):

```diff
- <a href="docs/gallery/editorial-1610/awesome-llm-apps-light-150k.svg#gh-light-mode-only"><img src="docs/gallery/editorial-1610/awesome-llm-apps-light-150k.svg" width="100%" alt="Awesome LLM Apps. AI Agents, Skills &amp; RAG Apps. 150K GitHub Stars."></a>
- <a href="docs/gallery/editorial-1610/awesome-llm-apps-150k.svg#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/awesome-llm-apps-150k.svg" width="100%" alt="Awesome LLM Apps. AI Agents, Skills &amp; RAG Apps. 150K GitHub Stars."></a>
- <a href="advanced_llm_apps/excaliflow/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/excaliflow.svg" alt="Sketch a system and animate how data moves through it"></a>
- <a href="advanced_llm_apps/excaliflow/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/excaliflow.svg" alt="Sketch a system and animate how data moves through it"></a><br>
- <a href="voice_ai_agents/insurance_claim_live_agent_team/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/insurance-claim-live-team.svg" alt="Collect a claim for an adjuster to review"></a>
- <a href="voice_ai_agents/insurance_claim_live_agent_team/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/insurance-claim-live-team.svg" alt="Collect a claim for an adjuster to review"></a><br>
- <a href="plugins/open-capture/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/open-capture.svg" alt="Record a UI change for a pull request"></a>
- <a href="plugins/open-capture/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/open-capture.svg" alt="Record a UI change for a pull request"></a><br>
- <a href="agent_skills/self-improving-agent-skills/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/self-improving-agent-skills.svg" alt="Compare a skill with a revised version"></a>
- <a href="agent_skills/self-improving-agent-skills/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/self-improving-agent-skills.svg" alt="Compare a skill with a revised version"></a><br>
- <a href="advanced_ai_agents/multi_agent_apps/agent_teams/ai_pr_review_agent_team/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/openbot-pr-review-team.svg" alt="Test pull requests and flag those that need review"></a>
- <a href="advanced_ai_agents/multi_agent_apps/agent_teams/ai_pr_review_agent_team/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/openbot-pr-review-team.svg" alt="Test pull requests and flag those that need review"></a><br>
- <a href="always_on_agents/always_on_hn_briefing_agent/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/always-on-hn-briefing.svg" alt="Rank stories for a morning digest"></a>
- <a href="always_on_agents/always_on_hn_briefing_agent/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/always-on-hn-briefing.svg" alt="Rank stories for a morning digest"></a><br>
- Give your coding agent a new skill in 10 seconds:
- Or clone and run any agent in 30 seconds:
- *   [🌐 Openwork - Open Browser Automation Agent](https://github.com/accomplish-ai/coworker) <sub>↗ external</sub> - Open-source agent that operates a real browser
- <h1 align="center"><picture>
- <source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/awesome-llm-apps-150k.svg">
- <img src="docs/gallery/editorial-1610/awesome-llm-apps-light-150k.svg" width="100%" alt="Awesome LLM Apps. AI Agents, Skills &amp; RAG Apps. 150K GitHub Stars.">
- </picture></h1>
- <td align="center" width="33%" valign="top"><a href="advanced_llm_apps/excaliflow/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/editorial/excaliflow.svg"><img src="docs/gallery/editorial-1610/editorial-light/excaliflow.svg" alt="Sketch a system and animate how data moves through it"></picture><br><sub><b>ExcaliFlow</b></sub></a></td>
- <td align="center" width="33%" valign="top"><a href="voice_ai_agents/insurance_claim_live_agent_team/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/editorial/insurance-claim-live-team.svg"><img src="docs/gallery/editorial-1610/editorial-light/insurance-claim-live-team.svg" alt="Collect a claim for an adjuster to review"></picture><br><sub><b>Insurance Claim Live Agent Team</b></sub></a></td>
- <td align="center" width="33%" valign="top"><a href="plugins/open-capture/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/editorial/open-capture.svg"><img src="docs/gallery/editorial-1610/editorial-light/open-capture.svg" alt="Record a UI change for a pull request"></picture><br><sub><b>Open Capture</b></sub></a></td>
- <td align="center" width="33%" valign="top"><a href="agent_skills/self-improving-agent-skills/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/editorial/self-improving-agent-skills.svg"><img src="docs/gallery/editorial-1610/editorial-light/self-improving-agent-skills.svg" alt="Compare a skill with a revised version"></picture><br><sub><b>Self-Improving Agent Skills</b></sub></a></td>
- <td align="center" width="33%" valign="top"><a href="advanced_ai_agents/multi_agent_apps/agent_teams/ai_pr_review_agent_team/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/editorial/openbot-pr-review-team.svg"><img src="docs/gallery/editorial-1610/editorial-light/openbot-pr-review-team.svg" alt="Test pull requests and flag those that need review"></picture><br><sub><b>OpenBot Proactive AI Agent</b></sub></a></td>
- <td align="center" width="33%" valign="top"><a href="always_on_agents/always_on_hn_briefing_agent/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/editorial/always-on-hn-briefing.svg"><img src="docs/gallery/editorial-1610/editorial-light/always-on-hn-briefing.svg" alt="Rank stories for a morning digest"></picture><br><sub><b>Always-on HN Briefing Agent</b></sub></a></td>
- <div align="center">
- # Awesome LLM Apps
- **100+ open-source AI agents, agent skills, and RAG apps. Hand-built, tested end-to-end, Apache-2.0.**
- Clone it, ship it, sell it - 100% free and open-source
- Works with Claude, Gemini, GPT, DeepSeek, Llama, Qwen and other open-source models.
- **[Step-by-step tutorials on Unwind AI](https://www.theunwindai.com)** · **[Quick start](#-run-one-now)** · **[Browse all templates](#-browse-all-templates)**
- <a href="https://trendshift.io/repositories/9876" target="_blank">
- <img src="https://trendshift.io/api/badge/repositories/9876" width="220" alt="Featured on Trendshift as the #1 repository of the day">
- </a>
- <br>
- <td width="33.3%" align="center">
- <a href="agent_skills/project-graveyard/"><img src="docs/gallery/project-graveyard.png" alt="Project Graveyard: an agent that autopsies your dead side projects"></a>
- <sub><b>Project Graveyard</b></sub>
- </td>
- <a href="voice_ai_agents/insurance_claim_live_agent_team/"><img src="docs/gallery/insurance-claim-live-team.png" alt="Insurance Claim Live Agent Team: voice claims settled in real time"></a>
- <sub><b>Insurance Claim Live Agent Team</b></sub>
- <a href="advanced_ai_agents/single_agent_apps/ai_fraud_investigation_agent/"><img src="docs/gallery/ai-fraud-investigation.png" alt="AI Fraud Investigation Agent: public records, cross-examined"></a>
- <sub><b>AI Fraud Investigation Agent</b></sub>
- <td align="center">
- <a href="agent_skills/self-improving-agent-skills/"><img src="docs/gallery/self-improving-agent-skills.png" alt="Self-Improving Agent Skills: skills that rewrite themselves against evals"></a>
- <sub><b>Self-Improving Agent Skills</b></sub>
- <a href="advanced_ai_agents/multi_agent_apps/agent_teams/ai_pr_review_agent_team/"><img src="docs/gallery/openbot-pr-review-team.png" alt="OpenBot Proactive AI Agent: tests every new pull request on its own"></a>
- <sub><b>OpenBot Proactive AI Agent</b></sub>
- ... (62 more deletions)
+ *   [🛡️ AI Agent Governance](advanced_ai_agents/single_agent_apps/ai_agent_governance/) - Set rules to allow, block or require human approval for agent actions
+ *   [🎮 AI Negotiation Battle Simulator](advanced_ai_agents/multi_agent_apps/ai_negotiation_battle_simulator/) - Watch two AI agents negotiate a deal in real time, offer by offer
+ *   [🎬 Multimodal Video Moment Finder](advanced_llm_apps/multimodal_video_moment_finder/) - Describe a scene or upload a screenshot to jump to the matching moment in a video.
+ <a href="docs/gallery/adaptive/awesome-llm-apps-150k.svg"><img src="docs/gallery/adaptive/awesome-llm-apps-150k.svg" width="100%" alt="Awesome LLM Apps. AI Agents, Skills &amp; RAG Apps. 150K GitHub Stars."></a>
+ <a href="advanced_llm_apps/excaliflow/"><img src="docs/gallery/adaptive/excaliflow.svg" alt="Sketch a system and animate how data moves through it"></a><br>
+ <a href="voice_ai_agents/insurance_claim_live_agent_team/"><img src="docs/gallery/adaptive/insurance-claim-live-team.svg" alt="Collect a claim for an adjuster to review"></a><br>
+ <a href="plugins/open-capture/"><img src="docs/gallery/adaptive/open-capture.svg" alt="Record a UI change for a pull request"></a><br>
+ <a href="agent_skills/self-improving-agent-skills/"><img src="docs/gallery/adaptive/self-improving-agent-skills.svg" alt="Compare a skill with a revised version"></a><br>
+ <a href="advanced_ai_agents/multi_agent_apps/agent_teams/ai_pr_review_agent_team/"><img src="docs/gallery/adaptive/openbot-pr-review-team.svg" alt="Test pull requests and flag those that need review"></a><br>
+ <a href="always_on_agents/always_on_hn_briefing_agent/"><img src="docs/gallery/adaptive/always-on-hn-briefing.svg" alt="Rank stories for a morning digest"></a><br>
+ Install Project Graveyard for your coding agent:
+ Or run the AI Travel Agent. Enter your OpenAI and SerpAPI keys in the app. API usage may cost money.
+ <h1 align="center">
+ <a href="docs/gallery/editorial-1610/awesome-llm-apps-light-150k.svg#gh-light-mode-only"><img src="docs/gallery/editorial-1610/awesome-llm-apps-light-150k.svg" width="100%" alt="Awesome LLM Apps. AI Agents, Skills &amp; RAG Apps. 150K GitHub Stars."></a>
+ <a href="docs/gallery/editorial-1610/awesome-llm-apps-150k.svg#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/awesome-llm-apps-150k.svg" width="100%" alt="Awesome LLM Apps. AI Agents, Skills &amp; RAG Apps. 150K GitHub Stars."></a>
+ </h1>
+ <td align="center" width="33%" valign="top">
+ <a href="advanced_llm_apps/excaliflow/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/excaliflow.svg" alt="Sketch a system and animate how data moves through it"></a>
+ <a href="advanced_llm_apps/excaliflow/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/excaliflow.svg" alt="Sketch a system and animate how data moves through it"></a><br>
+ <a href="advanced_llm_apps/excaliflow/"><sub><b>ExcaliFlow</b></sub></a>
+ </td>
+ <a href="voice_ai_agents/insurance_claim_live_agent_team/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/insurance-claim-live-team.svg" alt="Collect a claim for an adjuster to review"></a>
+ <a href="voice_ai_agents/insurance_claim_live_agent_team/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/insurance-claim-live-team.svg" alt="Collect a claim for an adjuster to review"></a><br>
+ <a href="voice_ai_agents/insurance_claim_live_agent_team/"><sub><b>Insurance Claim Live Agent Team</b></sub></a>
+ <a href="plugins/open-capture/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/open-capture.svg" alt="Record a UI change for a pull request"></a>
+ <a href="plugins/open-capture/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/open-capture.svg" alt="Record a UI change for a pull request"></a><br>
+ <a href="plugins/open-capture/"><sub><b>Open Capture</b></sub></a>
+ <a href="agent_skills/self-improving-agent-skills/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/self-improving-agent-skills.svg" alt="Compare a skill with a revised version"></a>
+ <a href="agent_skills/self-improving-agent-skills/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/self-improving-agent-skills.svg" alt="Compare a skill with a revised version"></a><br>
+ <a href="agent_skills/self-improving-agent-skills/"><sub><b>Self-Improving Agent Skills</b></sub></a>
+ <a href="advanced_ai_agents/multi_agent_apps/agent_teams/ai_pr_review_agent_team/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/openbot-pr-review-team.svg" alt="Test pull requests and flag those that need review"></a>
+ <a href="advanced_ai_agents/multi_agent_apps/agent_teams/ai_pr_review_agent_team/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/openbot-pr-review-team.svg" alt="Test pull requests and flag those that need review"></a><br>
+ <a href="advanced_ai_agents/multi_agent_apps/agent_teams/ai_pr_review_agent_team/"><sub><b>OpenBot Proactive AI Agent</b></sub></a>
+ <a href="always_on_agents/always_on_hn_briefing_agent/#gh-light-mode-only"><img src="docs/gallery/editorial-1610/editorial-light/always-on-hn-briefing.svg" alt="Rank stories for a morning digest"></a>
+ <a href="always_on_agents/always_on_hn_briefing_agent/#gh-dark-mode-only"><img src="docs/gallery/editorial-1610/editorial/always-on-hn-briefing.svg" alt="Rank stories for a morning digest"></a><br>
+ <a href="always_on_agents/always_on_hn_briefing_agent/"><sub><b>Always-on HN Briefing Agent</b></sub></a>
+ <a name="top"></a>
+ <h1 align="center"><picture>
+ <source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/awesome-llm-apps-150k.svg">
+ <img src="docs/gallery/editorial-1610/awesome-llm-apps-light-150k.svg" width="100%" alt="Awesome LLM Apps. AI Agents, Skills &amp; RAG Apps. 150K GitHub Stars.">
+ </picture></h1>
+ <div align="center">
+ AI agents, skills, and RAG apps built with Gemini, OpenAI GPT, Claude and open-source models.
+ **100% free and open source.** Clone&nbsp;it,&nbsp;ship&nbsp;it,&nbsp;sell&nbsp;it.
+ [🚀 Quick start](#-run-one-now) · [📂 All projects](#-browse-all-templates) · [📖 Tutorials](https://www.theunwindai.com)
+ ## Featured projects
+ <td align="center" width="33%" valign="top"><a href="advanced_llm_apps/excaliflow/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/editorial/excaliflow.svg"><img src="docs/gallery/editorial-1610/editorial-light/excaliflow.svg" alt="Sketch a system and animate how data moves through it"></picture><br><sub><b>ExcaliFlow</b></sub></a></td>
+ <td align="center" width="33%" valign="top"><a href="voice_ai_agents/insurance_claim_live_agent_team/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/editorial/insurance-claim-live-team.svg"><img src="docs/gallery/editorial-1610/editorial-light/insurance-claim-live-team.svg" alt="Collect a claim for an adjuster to review"></picture><br><sub><b>Insurance Claim Live Agent Team</b></sub></a></td>
+ <td align="center" width="33%" valign="top"><a href="plugins/open-capture/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/editorial/open-capture.svg"><img src="docs/gallery/editorial-1610/editorial-light/open-capture.svg" alt="Record a UI change for a pull request"></picture><br><sub><b>Open Capture</b></sub></a></td>
+ <td align="center" width="33%" valign="top"><a href="agent_skills/self-improving-agent-skills/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/gallery/editorial-1610/editorial/self-improving-agent-skills.svg"><img src="docs/gallery/editorial-1610/editorial-light/self-improving-agent-skills.svg" alt="Compare a skill with a revised version"></picture><br><sub><b>Self-Improving Agent Skills</b></sub></a></td>
+ ... (25 more additions)
```



#### [awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images)

##### Commit Changes

No file changes detected.

#### [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

##### Commit Changes

No file changes detected.

#### [Awesome-Dify-Workflow](https://github.com/svcvit/Awesome-Dify-Workflow)

##### Commit Changes

- [8a65b92](https://github.com/svcvit/Awesome-Dify-Workflow/commit/8a65b923d07fa9ba10c583568fe95cde1c7dc172) 更新 OpenDesign 赞助文案 - svcvit
- [9e797b0](https://github.com/svcvit/Awesome-Dify-Workflow/commit/9e797b0a21ad0411bd1e16425e61df3c7b51907b) 增加 OpenDesign 赞助 - svcvit


##### File Content Changes

**README_EN.md** (Modified, +15 -1 lines):

```diff
- <td>Thanks to OpenDesign for sponsoring this project! Your workflow runs, but the UI is still stuck at "good enough"? <b>OpenDesign is the first collaborative AI design agent workspace</b>: start from a plain description, then use the coding agent you already know (Claude Code, Codex, and more) or OpenDesign Cloud to build prototypes that follow your design system. Share them with your team, collect feedback, and let the agent keep refining in the same project, with no more shuttling between mockups, screenshots and chat threads. It is open source under Apache 2.0, so skills, templates, design systems and plugins can all be shaped to your own process. Dify gets the flow working; OpenDesign makes it look good. <a href="https://go.open-design.ai/?utm_source=affiliate&utm_medium=creator&utm_campaign=affiliate_evergreen&utm_content=aff_096&ref=aa69d52ca2c64d45b073235e4cc826cd">Try it here</a>!</td>
+ <td>Thanks to OpenDesign for sponsoring this project! OpenDesign is an open-source AI design and multimodal creation platform with 100K+ GitHub stars. Its OpenDesign Router offers a cost-effective, all-in-one model subscription and API service: with a single key, you can reliably call 100+ mainstream LLMs such as Claude, GPT, Gemini and DeepSeek, plus the latest image and video models such as Nano Banana 3, Seedream 5.5, Seedance and HappyWan, from Dify (OpenAI-compatible API), Claude Code, Codex and all kinds of agent workflows. Sign up through <a href="https://go.open-design.ai/?utm_source=affiliate&utm_medium=creator&utm_campaign=affiliate_evergreen&utm_content=aff_096&ref=aa69d52ca2c64d45b073235e4cc826cd">this link</a> and make your first subscription to get an extra quota reset card!</td>
+ ## ❤️ Sponsors
+ <details open>
+ <summary>Click to collapse</summary>
+ <table>
+ <tr>
+ <td width="180"><a href="https://go.open-design.ai/?utm_source=affiliate&utm_medium=creator&utm_campaign=affiliate_evergreen&utm_content=aff_096&ref=aa69d52ca2c64d45b073235e4cc826cd"><img src="assets/partners/logos/opendesign.svg" alt="OpenDesign" width="150"></a></td>
+ <td>Thanks to OpenDesign for sponsoring this project! Your workflow runs, but the UI is still stuck at "good enough"? <b>OpenDesign is the first collaborative AI design agent workspace</b>: start from a plain description, then use the coding agent you already know (Claude Code, Codex, and more) or OpenDesign Cloud to build prototypes that follow your design system. Share them with your team, collect feedback, and let the agent keep refining in the same project, with no more shuttling between mockups, screenshots and chat threads. It is open source under Apache 2.0, so skills, templates, design systems and plugins can all be shaped to your own process. Dify gets the flow working; OpenDesign makes it look good. <a href="https://go.open-design.ai/?utm_source=affiliate&utm_medium=creator&utm_campaign=affiliate_evergreen&utm_content=aff_096&ref=aa69d52ca2c64d45b073235e4cc826cd">Try it here</a>!</td>
+ </tr>
+ </table>
+ </details>
```



#### [system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

##### Commit Changes

No file changes detected.

