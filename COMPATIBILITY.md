# Compatibility

The agent versions this plugin was checked against, what each check showed, and what was not checked. All checks ran on Windows 11 Pro.

## 0.2.0: Antigravity and Gemini CLI, 11 December 2026

Version 0.2.0 adds Antigravity and Gemini CLI. Gemini CLI reads `gemini-extension.json` at the repository root. Both read agent definitions from `agents/`, in a format that differs from Claude Code's, so the cold reader now has two files:

- `hosts/claude-code/agents/cold-reader.md` for Claude Code, which `.claude-plugin/plugin.json` names in `agents`. With that field set, Claude Code loads only the named file and leaves `agents/` alone.
- `agents/cold-reader.md` for Antigravity and Gemini CLI, with `tools: [read_file]` and no Claude Code keys.

The skill now sends the cold reader the brief's full text on every agent except Claude Code, because a subagent there may not be allowed to open files in the plugin's folder.

| Agent | Version | Source | Check | Outcome |
| --- | --- | --- | --- | --- |
| Claude Code | 2.1.337 | local checkout | `claude plugin validate .` | passed. The plugin-directory checks note that there is no LICENSE or icon; submitting to that directory is out of scope |
| Claude Code | 2.1.337 | local checkout, isolated `CLAUDE_CONFIG_DIR` | `marketplace add`, `install`, `plugin details` | installed as 0.2.0 with the skill `copywriting` and one agent, `cold-reader` |
| Claude Code | 2.1.337 | a probe plugin with `agents` set in its manifest and a second agent file in `agents/` | `plugin details` | only the agent named in the manifest loaded |
| Codex CLI | 0.163.0 | local checkout, isolated `CODEX_HOME` | `marketplace add`, `plugin add`, `codex debug prompt-input` | installed as 0.2.0; the model sees `agent-copywriting:copywriting` |
| Antigravity CLI (`agy`) | 1.5.27 | 0.1.1 | `agy plugin validate . --strict` | failed: `tools: Read` is a string where Antigravity expects a list, so its loader skipped the cold reader |
| Antigravity CLI | 1.5.27 | local checkout | `agy plugin validate . --strict` | passed: 1 skill, 1 agent. The only note is that there is no logo |
| Antigravity CLI | 1.5.27 | local checkout as a workspace plugin, print mode, the user's account | "Give this announcement a cold read. The readers are our warehouse staff…" with a short notice | the skill loaded, read `cold-read.md`, called `invoke_subagent` with the plugin's `cold-reader` and the brief's full text, and returned the reader's report. About 50 seconds |
| Gemini CLI | 0.73.0 | local checkout, isolated `GEMINI_CLI_HOME` | `extensions validate .`, `extensions install`, `extensions list` | validated and installed; the list shows the agent skill `copywriting` |
| Gemini CLI | 0.73.0 | Gemini CLI's own `loadAgentsFromDirectory`, run on `agents/` | load the cold reader | 0.1.1 was rejected: `tools` must be a list, and `omitClaudeMd` is an unknown key. 0.2.0 loads as `cold-reader` with `tools: ["read_file"]` |

From GitHub at commit `6e11d03`, each agent in an isolated home:

| Agent | Version | Check | Outcome |
| --- | --- | --- | --- |
| Claude Code | 2.1.337 | `claude plugin marketplace add ossianravn/agent-copywriting`, `claude plugin install agent-copywriting@agent-copywriting`, `plugin details` | 0.2.0 with the skill `copywriting` and the agent `cold-reader` |
| Codex CLI | 0.163.0 | `codex plugin marketplace add ossianravn/agent-copywriting`, `codex plugin add agent-copywriting@agent-copywriting`, `codex debug prompt-input` | 0.2.0 in the plugin cache; the model sees `agent-copywriting:copywriting` |
| Antigravity CLI | 1.5.27 | `agy plugin install https://github.com/ossianravn/agent-copywriting`, `agy plugin list` | 0.2.0 with 1 skill and 1 agent |
| Gemini CLI | 0.73.0 | `gemini extensions install https://github.com/ossianravn/agent-copywriting`, `extensions list`, Gemini CLI's agent loader on the installed `agents/` | 0.2.0 from the Git source with the skill `copywriting`; `cold-reader` loads. Without `--consent` the install waits for confirmation, so a script must pass that flag |

Read in Gemini CLI 0.73.0's source and docs, not observed in a session: every skill becomes a `/name` command, extension agents load from `agents/`, and subagents are on unless `experimental.enableAgents` is false. Antigravity's subagent docs say a misspelled tool name may make a subagent hang, which is why the Antigravity and Gemini CLI agent names `read_file` and nothing from Claude Code.

Not checked for 0.2.0: a live Gemini CLI session (this machine has no Gemini sign-in), the Antigravity app, a full writing request in Antigravity, the evals on any agent but Claude Code, and macOS or Linux.

## 0.1.x, 18 November 2026

| Agent | Version | Source | Check | Outcome |
| --- | --- | --- | --- | --- |
| Claude Code | 2.1.325 | local checkout | `claude plugin eval . --runs 1` on the first seven cases | 25 of 30 criteria met with the plugin, 18 without |
| Claude Code | 2.1.325 | local checkout | the eighth case, `results-table-scan`, twice | the table passed in 2 of 2 runs with the plugin and 0 of 2 without |
| Codex CLI | 0.163.0 | GitHub | `marketplace add`, `plugin add`, then a request for copy | the skill loaded, and the cold read ran in a new subagent |
