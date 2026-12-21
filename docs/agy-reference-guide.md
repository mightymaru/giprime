# Antigravity CLI (`agy`) Reference Guide

A practical reference for working together in the Antigravity CLI, tailored to onboarding and building web projects (like Astro + Storyblok + Netlify).

---

## 1. Core Interface & Slash Commands

* **Launch / Exit:** Run `agy` to start the interactive TUI. Exit with `/exit`, `/quit`, or `Ctrl+D` twice.
* **CLI Flags:** Run `agy --help` for command-line flags and non-interactive modes.
* **Configuration:** Stored in `~/.gemini/antigravity-cli/settings.json`.

| Slash Command | Purpose |
| :--- | :--- |
| `/help` | List all available slash commands in the TUI. |
| `/plan` | Generate a step-by-step plan before executing complex changes. |
| `/grill-me` | Interactive interview to align on requirements and edge cases before coding. |
| `/goal` | Extra-thorough, long-running mode that keeps going until the goal is met. |
| `/compact` | Summarize/compact conversation history when context gets long. |
| `/learn` | Extract lessons from corrections or setups into a Rule or Skill proposal. |
| `/schedule` | Set one-shot timers or recurring cron jobs (agent wakeups). |
| `/browser` | Enable Chromium-based browser automation for testing live web apps. |
| `/swarm` | Launch a multi-agent team on a shared message board. |
| `/artifact` | View and review generated markdown artifacts. |

---

## 2. Default 5-Step Website Onboarding Workflow

1. **Orient & Audit (Read-Only First)**
   * Inspect `package.json`, framework config, `README.md`, `.env.example`, `git status`, and recent commits (`git log -n 10 --oneline`).
   * Use a `research` subagent for broad codebase surveys to keep the main context clean.
2. **Establish a Baseline**
   * Verify the runtime/environment, install dependencies, and run existing checks (build, typecheck, lint, tests).
   * Start the dev server as a background daemon so there is a live local URL to test against.
3. **Align Before Coding**
   * Use `/plan` when requirements are clear, or `/grill-me` when requirements or architecture need clarification.
4. **Tight Implement-and-Verify Loops**
   * Make small, focused edits and immediately verify with typechecks, tests, and `/browser`.
5. **Persist Project Knowledge**
   * Capture project-specific quirks and commands using `/learn` or a workspace rule so future sessions start with that context.

---

## 3. Multi-Agent Patterns: Subagents vs. `run_workflow` vs. `/swarm`

| | Subagents (`invoke_subagent`) | Workflows (`run_workflow`) | Swarms (`/swarm`) |
| :--- | :--- | :--- | :--- |
| **Mental Model** | Delegate a task to an assistant | Orchestrate a pipeline in Python | Lead a team on a shared message board |
| **Control Flow** | Ad-hoc (launch & message as needed) | Deterministic code (`parallel`, `pipeline`, `phase`) | Collaborative (agents post, @mention, & coordinate) |
| **Scale** | 1 to a few focused tasks | Many items (10s–100s of files/checks) | Multiple specialized roles working concurrently |
| **Best For** | Isolated research, side-tasks, keeping main context clean | Fan-out/fan-in over many files, staged pipelines | Complex builds (e.g., frontend + backend + tests in parallel) |

---

## 4. `/learn` vs. Workspace Rules

* **`/learn` (The Process):** An interactive command you run after solving a tricky setup or correcting agent behavior. It analyzes the conversation, classifies the lesson as a **Rule** (guardrail) or **Skill** (multi-step procedure), and creates a `learning_proposal.md` for your approval before modifying any files.
* **Workspace Rule (The Artifact):** A persistent Markdown file in the project's rules directory that is automatically loaded into context every session (e.g., *"Always run `astro build` via Docker"*).

---

## 5. Environment & Docker Strategy

When the host is a minimal/hardened container without `node`, `pnpm`, or `bun` installed:
1. **Prefer Containers:** Use the project's Docker wrapper (e.g., `dc.sh`) or an ephemeral container matching `package.json`:
   ```bash
   docker run --rm -v "$PWD":/app -w /app node:24.19.0 npx astro build
   ```
2. **Fallback:** Install a user-space runtime (`fnm`, `bun`) into `~/.local` if Docker isn't an option.
3. **Persist:** Record the working build/dev command via `/learn` or a workspace rule.

---

## 6. Background Tasks, `manage_task` & `/schedule`

* **Background Tasks:** Long-running commands auto-background; daemons (e.g., `astro dev`) stay alive indefinitely. The runtime notifies the agent when tasks finish—no polling needed.
* **`manage_task`:** Internal tool used to `list` active tasks/schedules, check `status` and logs, `send_input` to `stdin`, or `kill` tasks/cancel schedules.
* **`/schedule`:** Managed by the **Antigravity runtime's scheduler** (not OS `crontab`). Supports one-shot timers (`DurationSeconds` with optional `TimerCondition`) and recurring 5-field cron jobs (`CronExpression`) that wake the agent up with a `Prompt`.
* **Verification:** Check live state with `manage_task` / `manage_subagents`, cross-check on disk (`git status`, `git diff`), watch for `<SYSTEM_MESSAGE>` alerts, or inspect `transcript.jsonl`.

---

## 7. Browser Testing (`/browser`)

* Runs a managed **Chromium** instance under the hood.
* Lets the agent open URLs (including local dev servers), click elements, fill forms, inspect console/DOM state, and take screenshots.
* Respects anti-bot/CAPTCHA boundaries (stops and hands control to the user if gated).

---

## 8. MCP Servers (`mcp-gateway`)

* **Model Context Protocol (MCP):** Connects `agy` to external tools and APIs (e.g., Figma, GitHub, Storyblok, Netlify, databases).
* **Eager vs. Lazy:** Tools can be loaded upfront (Eager) or on demand via `call_mcp_tool` (Lazy) to save context.
* **`mcp-gateway`:** Dynamically discovers (`mcp-find`), configures (`mcp-add`, `mcp-config-set`), and executes (`mcp-exec`) MCP servers.
* **Example (Figma):** Connect Figma via `mcp-gateway` → fetch exact spacing, colors, and layout from a Figma frame URL → implement in Astro/Tailwind → verify in `/browser`.
