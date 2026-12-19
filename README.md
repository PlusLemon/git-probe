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

### 2026-12-19T03:56:54

#### [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

##### Commit Changes

- [04fb2d6](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/04fb2d6d4c81b83df8f04c53057584f7ad4aaca3) Merge pull request #1444 from moamen-ui/add-arabic-text-doctor-skill - Shubham Saboo
- [b1e314e](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/b1e314eddbfb29b733915ee507104537494f3544) Merge pull request #1554 from ruijiezh67/add-shift-brief - Shubham Saboo
- [926a7f4](https://github.com/Shubhamsaboo/awesome-llm-apps/commit/926a7f4bbc42cb9bbdbe1d9b11ed1eae8feb7aa8) Merge pull request #1570 from ryanvii/feat/financial-claim-verifier - Shubham Saboo


##### File Content Changes

**README.md** (Modified, +3 -0 lines):

```diff
+ *   [🔤 Arabic Text Doctor](agent_skills/arabic-text-doctor/) - Checks Arabic text for hidden encoding, punctuation, and digit problems (PDF presentation forms, Persian lookalike letters, tatweel, bidi controls) and applies only safe mechanical fixes
+ *   [📨 Shift Brief](agent_skills/shift-brief/) - Hands a sub-task to a labmate as a bundle their agent can start from alone, checked for missing files and leaked secrets before you send it
+ *   [🧾 Financial Claim Verifier](rag_tutorials/financial_claim_verifier/) - Catch wrong-year citations and unsupported inputs by recomputing LLM answers from PDF cells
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

