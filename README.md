<h1 align="center">Agent Copywriting</h1>

<p align="center">
  <b>Makes your coding agent's emails, docs and web pages get to the point and make sense to readers who never saw your conversation.</b><br>
  A plugin for Claude Code, Codex, Antigravity and Gemini CLI.
</p>

<p align="center">
  <a href="#install"><img src="https://img.shields.io/badge/version-0.2.1-1f5f8b" alt="Version 0.2.1"></a> <a href="#claude-code"><img src="https://img.shields.io/badge/Claude%20Code-plugin-D97757" alt="Claude Code plugin"></a> <a href="#codex"><img src="https://img.shields.io/badge/Codex-plugin-111111" alt="Codex plugin"></a> <a href="#antigravity"><img src="https://img.shields.io/badge/Antigravity-plugin-3367D6" alt="Antigravity plugin"></a> <a href="#gemini-cli"><img src="https://img.shields.io/badge/Gemini%20CLI-extension-8E75B2" alt="Gemini CLI extension"></a> <a href="#test-results-25-of-30-quality-criteria-met-with-the-plugin-18-without"><img src="https://img.shields.io/badge/test%20criteria%20met-25%2F30%20with%20the%20plugin%2C%2018%2F30%20without-2e7d32" alt="Test criteria met: 25 of 30 with the plugin, 18 of 30 without"></a>
</p>

<p align="center">
  <a href="#example">Example</a> · <a href="#install">Install</a> · <a href="#use">Use</a> · <a href="#how-it-works">How it works</a> · <a href="#test-results-25-of-30-quality-criteria-met-with-the-plugin-18-without">Test results</a> · <a href="#questions-you-might-have">Questions</a>
</p>

---

Ask a coding agent for an email to your customers, and it often writes as if they had followed your conversation: it uses your project's internal names and mentions "the new flow" as if they knew what that is. It also tends to hold the main news back and add lines written for effect. Your customers have only the email, and they stop reading when it stops being useful to them.

Once the plugin is installed, the agent uses it whenever you ask for a text that someone else will read: an email, an article, documentation such as a README, an announcement, slides, a landing page or the text inside an app, in any language the model writes well. Commit messages, code comments and the agent's replies to you stay as they are.

For each text, the agent first works out who will read it and what they already know. It explains or leaves out everything from your conversation that the reader hasn't seen, puts the point first, and cuts every sentence the reader would not miss. For anything longer than a short message, a second agent, which is given nothing but the draft, then reads it as the reader would and reports where it got lost. The writing agent fixes those places. You get the text ready to use, with a short note on what the agent assumed and what you should check.

In seven test cases, each run once, Claude Code was given the same writing request with and without the plugin. Claude Sonnet judged both texts against three to five criteria per case, written by the plugin's author, such as "a customer who has seen nothing but this email can understand every reference in it". Of the 30 criteria in all, the texts written with the plugin met 25, and those written without it met 18. These tests have not been run in Codex, Antigravity or Gemini CLI; [Compatibility](#compatibility) lists what was checked there.

The plugin is a set of instructions and one agent definition, with no scripts, servers or account, and it runs on your agent's own model and usage. In the tests, a request with the plugin took 40 to 100 seconds and cost 0.16 to 0.38 USD in model usage, against 20 to 50 seconds and 0.10 to 0.18 USD without it.

## Example

In a test case added after those seven, Claude Code was asked for a short block on the landing page of Sitecheck, a made-up service that checks websites for accessibility. The block was to explain the four results a check can have. The request included the definitions Sitecheck's team uses internally, such as "pass: the evidence satisfies the rule, and the finding cites it", and said that a check covers up to 500 pages against 64 rules from WCAG 2.2 AA. The case ran three times with the plugin and three times without, and one block from each is quoted below.

### Without the plugin: the internal terms copied onto the page

All three runs repeated the definitions almost word for word, so a visitor reads about "the evidence", "the rule" and "the finding" without being told what any of them is:

> - **Pass:** The evidence satisfies the rule, and the finding cites it.
> - **Fail:** The evidence shows the rule is violated, and the finding cites it.
> - **Unknown:** The rule applies, but the evidence is missing or inconclusive, for example content behind a login.
> - **N/A:** The rule doesn't apply to the page, for example a page with no forms.
>
> […]

### With the plugin: the internal terms introduced or replaced

Two of the three runs passed the judge's check that a visitor can tell what each thing in the block is, and this is one of them. It opens with what Sitecheck checks, taken from the request, so that "the rule" refers to something the visitor has read. In place of "evidence" and "finding" it names what the visitor will see: the page's HTML and a screenshot.

> **Four possible results for every rule on every page**
>
> Sitecheck tests up to 500 pages of your site against 64 rules from WCAG 2.2 AA.
>
> - **Pass:** The page meets the rule, and the report shows the HTML and a screenshot of what we checked.
> - **Fail:** The page breaks the rule, and the report shows the HTML and a screenshot of where.
> - **Unknown:** The rule applies, but we couldn't see enough to decide, for example because the content is behind a login.
> - **N/A:** The rule doesn't apply to this page, for example a form rule on a page with no forms.
>
> […]

Under the block, the agent wrote a note to the user:

> **The agent's note**
>
> - **I added a heading and one intro line.** Without them, a visitor wouldn't know what a "rule" is or what gets tested. If the hero already says "500 pages, 64 WCAG 2.2 AA rules," cut the intro line and keep the heading.
> - […]

## Install

### What you need

- One of these agents: Claude Code, the Codex CLI, Antigravity (the app or its `agy` command) or Gemini CLI. [Compatibility](#compatibility) lists the versions it was tested with.
- Nothing else. The plugin adds no programs to your machine and calls no service of its own.

### Claude Code

Inside Claude Code, submit:

```text
/plugin marketplace add ossianravn/agent-copywriting
```

Then submit:

```text
/plugin install agent-copywriting@agent-copywriting
```

The plugin is installed for your user account. Start a new session, or run `/reload-plugins` in the current one. Typing `/agent-copywriting:` now offers `copywriting`.

To install from a terminal instead, run:

```sh
claude plugin marketplace add ossianravn/agent-copywriting
```

```sh
claude plugin install agent-copywriting@agent-copywriting
```

`claude plugin details agent-copywriting@agent-copywriting` then lists the skill `copywriting` and the agent `cold-reader`.

### Codex

In a terminal, run:

```sh
codex plugin marketplace add ossianravn/agent-copywriting
```

Then run:

```sh
codex plugin add agent-copywriting@agent-copywriting
```

Start a new Codex session. `/skills` now lists `agent-copywriting:copywriting`.

### Antigravity

In a terminal, run:

```sh
agy plugin install https://github.com/ossianravn/agent-copywriting
```

It installs into `~/.gemini/config/plugins/agent-copywriting`, the plugins folder that the Antigravity app and `agy` share. Start a new conversation. `agy plugin list` now shows `agent-copywriting` with 1 skill and 1 agent.

### Gemini CLI

In a terminal, run:

```sh
gemini extensions install https://github.com/ossianravn/agent-copywriting
```

Answer yes when it asks you to confirm the installation, then start a new session. `gemini extensions list` now shows `agent-copywriting` with the agent skill `copywriting`.

Gemini CLI installs the plugin and accepts its cold reader, but no live Gemini CLI session has used it yet. [Compatibility](#compatibility) lists what was checked.

## Use

Ask for the text and say who it is for:

```text
Write the email that tells our customers about automatic invoicing. They are small trades businesses.
```

The agent loads the plugin's instructions when you ask it to write, edit, shorten or review a text for a reader. You can also call them by name:

| Agent | Command |
| --- | --- |
| Claude Code | `/agent-copywriting:copywriting` |
| Codex | Type `$` and choose `agent-copywriting:copywriting` |
| Antigravity | `/copywriting` |
| Gemini CLI | `/copywriting` |

You get the text, ready to use, and a short note under it. This is part of the note from a test run, for an office-move announcement written from the organiser's notes:

> **The agent's note**
>
> - **What I left out:** the 12% cheaper lease, the deposit dispute and the name "Projekt Elbe". They don't change anything the team has to do. […]
> - **Two things to check:** I said the key cards are handed out at the reception in the new office. Your notes don't say which reception, so please confirm. […]

To check a text you already have, ask for a cold read, which is a read by a second agent that sees only the text, and name the reader:

```text
Give this announcement a cold read. The readers are our warehouse staff, who will see it on the noticeboard.
```

## How it works

### The agent writes in seven steps

The plugin contains one skill: a set of instructions that the agent loads when you ask it for copy. The skill takes the agent through seven steps.

1. **Know the reader.** The agent answers four questions: who reads this, where they meet it, what they already know, and what they must know or do afterwards. Then it states the point of the text in one sentence.
2. **Separate its own context from the reader's.** The agent treats everything from your conversation as invisible to the reader: working names, earlier drafts, decisions, the request itself. Each thing the text mentions is explained on the page or left out.
3. **Choose the content and its order.** The point goes first. After it comes what this reader needs in order to understand it, trust it and act on it. For articles, emails, slides, landing pages and product text, the agent first reads a reference file with the conventions of that format.
4. **Write plain statements.** The agent says what is the case, with the actual number or name, and uses only facts it has. Where the text cannot work without a missing fact, it writes `[NEED: …]` for you to fill in. Headings, tables and figures are written to make sense alone, for the reader who scrolls before reading.
5. **Cut.** A sentence stays only if the reader would miss it. The agent then checks the draft for eleven habits that cost a reader effort, listed below.
6. **Get a cold read.** A second agent reads the draft as the reader would. The next section describes it.
7. **Hand over.** You get the text and the note described under [Use](#use).

### A second agent reads the draft with no context

A writer cannot forget what it knows, so it cannot tell whether its own draft stands alone. The skill therefore sends the draft to a cold reader. This is a new agent that receives three things: the draft, one line saying who the reader is and where they meet the text, and a short brief on how to read and what to report.

```mermaid
flowchart TD
    W["Writing agent<br/>knows your whole conversation"]
    R["Cold reader<br/>sees only the draft"]
    U(["You"])
    W -- "the draft and one line<br/>about the reader" --> R
    R -- "its report" --> W
    W -- "the revised text<br/>and a short note" --> U
```

The cold reader first scans the text as someone scrolling the page would, then reads it once, and reports:

- what it took the text to be after the opening
- the main point, in one sentence of its own
- each place where it stumbled, with the words quoted
- what it could have skipped
- what it still needed to know

The writing agent compares this report with the point it set in step 1. When the cold reader took away something else, the agent restructures the text. The writing agent also rewrites the places where the cold reader stumbled, cuts what the cold reader skipped, and passes the questions it cannot answer on to you.

On every agent, the cold reader gets the draft, the line about its reader and the brief on how to read, and none of your conversation. Which agent does the reading differs:

| Agent | The cold reader | What the cold reader can do and see |
| --- | --- | --- |
| Claude Code | The `cold-reader` agent that comes with the plugin | Only read files. It starts without your `CLAUDE.md` |
| Antigravity | The `cold-reader` subagent that comes with the plugin | Only read files |
| Gemini CLI | The `cold-reader` subagent that comes with the plugin | Only read files |
| Codex | An ordinary subagent that the skill starts, because Codex plugins cannot include agents | Use the same tools as your main agent, and read your `AGENTS.md` |

The agent runs a cold read by itself when the text is longer than a short message, or when a misreading would be costly. To skip it for one request, say so. To get one for a short text, ask for it.

A cold read is one extra short agent session. In the Claude Code test runs below, a request took 40 to 100 seconds and cost 0.16 to 0.38 USD with the plugin. Without it, the same requests took 20 to 50 seconds and cost 0.10 to 0.18 USD.

### The instructions describe what a sentence does, so they apply in any language

Many writing prompts list words and phrases to avoid. A list like that covers one language, and a model that is told to avoid one stock phrase tends to reach for the next. This skill contains no word list. It describes eleven habits by their effect on the reader:

| Habit the agent checks for | What a text with this habit does |
| --- | --- |
| Performing | A sentence is written for effect: a maxim that closes a paragraph, a question the writer answers at once |
| Starting from what something is not | The text denies an idea the reader never had, then corrects it |
| Leaked context | The text leans on something only the writer has seen |
| Referring to what was never introduced | The text speaks of "the run", "the check", "the evidence" as if the reader had met them, when they come from the writer's own model of the work |
| Telling the reader how to react | The text rates its own content: "Interestingly", "a significant step" |
| Saying it more than once | A short text previews its content, delivers it and sums it up |
| Filling a pattern | Items come in threes, every paragraph has the same shape, every bullet opens with a bold label |
| Covering everything | Every consideration is listed and none is ranked |
| Abstract where a specific exists | "Experts say", "the implementation of the solution" |
| Miscalibrated certainty | Qualifiers pile up, or a claim is firmer than its source |
| Compressing past clarity | Connecting words are dropped, arrows and undefined abbreviations take their place |

For each habit the skill also gives the repair, and the case where the habit is the right choice. A contrast, for example, is right when the reader really holds the other view.

## Test results: 25 of 30 quality criteria met with the plugin, 18 without

Nine test cases come with the plugin. Each gives the agent a realistic request, and a model judges the reply against three to five criteria in plain language, such as "a customer who has seen nothing but this email can understand every reference in it". The table is from the latest run of the first seven cases, on 18 November 2026 with Claude Code 2.1.325.

| Test case | Criteria met with the plugin | Criteria met without it |
| --- | --- | --- |
| Customer email, written from notes full of internal names | 5 of 5 | 4 of 5 |
| Interface text in Danish | 5 of 5 | 3 of 5 |
| Landing page for which no price or customer quote exists | 4 of 4 | 3 of 4 |
| Chat announcement in German | 4 of 5 | 3 of 5 |
| LinkedIn post | 2 of 3 | 1 of 3 |
| Edit of a colleague's newsletter piece | 2 of 3 | 1 of 3 |
| Slide deck for a decision | 3 of 5 | 3 of 5 |
| **All cases** | **25 of 30** | **18 of 30** |

Each case ran once, so the figures show a direction and will vary between runs. In earlier runs the editing case varied most.

The eighth case was added later. It asks for a results section with a table and checks that the table can be read without the text around it. With the plugin the table passed in 2 of 2 runs, and without it in 0 of 2.

The ninth case was added in version 0.2.1. It is the Sitecheck block shown under [Example](#example), and it checks that a visitor can tell what each thing in the block is. With the plugin the block passed in 2 of 3 runs, and without it in 0 of 3. All three plugin runs speak of "the report" without saying that Sitecheck produces one, and the judge failed one of them for it.

To run the cases yourself, use the eval runner that is part of Claude Code, from a clone of this repository:

```sh
claude plugin eval . --runs 1 --judge-model sonnet --no-publish
```

This starts 18 agent sessions on your own account: each case once with the plugin and once without. `--judge-model` sets the model that judges the replies, and `--no-publish` keeps the report on your machine, in `evals/results/`. The run of seven cases above cost about 2.70 USD.

## Questions you might have

<details>
<summary><b>Will it change how my agent talks to me?</b></summary>

No. The skill loads only when you ask for a text that someone else will read. The agent's replies to you, commit messages and code comments stay as they were.
</details>

<details>
<summary><b>Which languages does it work in?</b></summary>

Any language the model writes well. The instructions describe what a sentence does to the reader, so they carry over without a word list per language. The test cases include interface text in Danish and a chat announcement in German.
</details>

<details>
<summary><b>Will it make up facts to fill a gap?</b></summary>

The skill tells the agent to use only the facts it has. Where a text cannot work without one, such as the price on a pricing page, the agent asks you or writes `[NEED: …]` in its place, and its note lists what you should check. In the landing-page test case, which has no price and no customer quote, the reply with the plugin invented neither.
</details>

<details>
<summary><b>Can it edit a text I already have?</b></summary>

Yes. Ask it to edit, shorten or review the text and say who reads it. It keeps your claims, your degree of certainty and your voice, removes what the reader can do without, and tells you in its note where the substance itself looks wrong. Ask for a review only, and you get the cold reader's report with the changes it would make.
</details>

<details>
<summary><b>Does my text leave my machine?</b></summary>

Only the way everything else in your agent session does. The plugin runs inside your agent, on your agent's model and account, and has no server or network calls of its own.
</details>

<details>
<summary><b>Does it work with Task OS?</b></summary>

Yes. [Task OS](https://github.com/ossianravn/task-os-agent-plugin), a project assistant for the same four agents, uses this plugin for every draft that goes out to people when both are installed.
</details>

## Compatibility

| Agent | Version tested | What was checked |
| --- | --- | --- |
| Claude Code | 2.1.325 and 2.1.337 | Installed from GitHub; the test cases above; the skill and the `cold-reader` agent load from the plugin |
| Codex CLI | 0.163.0 | Installed from GitHub; the skill loads on a request for copy, and the cold read runs in a new subagent |
| Antigravity (`agy`) | 1.5.27 | Installed from GitHub with the skill and the `cold-reader` agent; a request for a cold read loads the skill, which runs that agent and returns its report |
| Gemini CLI | 0.73.0 | Installed from GitHub with the skill; the `cold-reader` agent passes Gemini CLI's own agent check. No live session has run yet |

[COMPATIBILITY.md](COMPATIBILITY.md) records each check with its date and source.

## Update and remove

- **Claude Code:** update with `claude plugin marketplace update agent-copywriting`, then `claude plugin update agent-copywriting@agent-copywriting`. Remove with `claude plugin uninstall agent-copywriting@agent-copywriting`.
- **Codex:** update with `codex plugin marketplace upgrade agent-copywriting`, which also updates the installed plugin. Remove with `codex plugin remove agent-copywriting@agent-copywriting`.
- **Antigravity:** update by running the [install command](#antigravity) again, which replaces the installed copy. Remove with `agy plugin uninstall agent-copywriting`.
- **Gemini CLI:** update with `gemini extensions update agent-copywriting`. Remove with `gemini extensions uninstall agent-copywriting`.

## What is in the repository

| Path in the repository | What it holds |
| --- | --- |
| `skills/copywriting/SKILL.md` | The seven steps |
| `skills/copywriting/references/` | The reference files for each format, the eleven habits and the brief for the cold reader |
| `hosts/claude-code/agents/cold-reader.md` | The cold reader for Claude Code |
| `agents/cold-reader.md` | The cold reader for Antigravity and Gemini CLI |
| `evals/` | The nine test cases and their criteria |
| `plugin.json`, `.claude-plugin/`, `.agents/plugins/`, `gemini-extension.json` | The manifests and marketplace files for each agent |

### For contributors

- Three manifests carry the version: `plugin.json` (Codex and Antigravity), `.claude-plugin/plugin.json` (Claude Code) and `gemini-extension.json` (Gemini CLI). Change all three together.
- The cold reader exists twice because the agents read different formats. Claude Code needs `tools: Read` and `omitClaudeMd`, and reads only the file its manifest names. Antigravity and Gemini CLI read `agents/`, and Gemini CLI rejects a file with keys it does not know. Keep the instructions in both files the same.
- Check the packaging with `claude plugin validate .`, `agy plugin validate . --strict` and `gemini extensions validate .`.

## Background: Strunk's rule for concise writing

The skill's rule for cutting a draft comes from William Strunk Jr., in *The Elements of Style*:

> Vigorous writing is concise. A sentence should contain no unnecessary words, a paragraph no unnecessary sentences, for the same reason that a drawing should have no unnecessary lines and a machine no unnecessary parts. This requires not that the writer make all sentences short or avoid all detail and treat subjects only in outline, but that every word tell.
