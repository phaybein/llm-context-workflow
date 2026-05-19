# LLM Context Workflow

A session management framework for AI coding agents (Claude Code, Cursor, Codex, etc.) to maintain context across multi-session engineering work.

## The Problem

AI coding agents lose context between sessions. Every new chat starts cold with no memory of what was decided, what was tried, or where you stopped. On long-running features this causes:

- Repeated mistakes (re-learning the same gotchas)
- Contradictory decisions across sessions
- Time wasted re-explaining the same background

This framework solves that with a structured set of files that agents read at session start and update at session end.

## How It Works

Each feature area gets a folder under `sessions/`. Inside, each ticket gets its own subfolder with five files that together capture everything an agent needs to resume work confidently.

```
sessions/
├── payments/
│   ├── OVERVIEW.md          ← Feature passport: rules, gotchas, ticket history
│   ├── TICKET-101/
│   │   ├── HANDOFF.md       ← Dynamic state: where we left off, next steps
│   │   ├── SYSTEM_FACTS.md  ← Static facts: file paths, commands, API details
│   │   ├── DECISION_LOG.md  ← Why we made each choice
│   │   ├── FILE_CHANGES.md  ← What files were touched and why
│   │   └── artifacts/       ← Raw data: logs, CSVs, API responses
│   └── TICKET-102/
│       └── ...
└── auth/
    ├── OVERVIEW.md
    └── TICKET-200/
        └── ...
```

## The Files

### `OVERVIEW.md`: The Feature Passport
One per feature area. The single entry point before starting any work in that area. Contains module rules (things that will break if violated), dependencies on other systems, ticket history, and hard-won gotchas.

### `HANDOFF.md`: The Brain
The dynamic file. Answers: *Where are we right now?* Updated at the end of every session. Contains current status, exact stopping point, and immediate next steps.

### `SYSTEM_FACTS.md`: The Manual
Static reference. File paths, API endpoints, environment variables, commands. Prevents the agent from hallucinating paths or flags.

### `DECISION_LOG.md`: The History
Why we did what we did. Each entry has context, decision, and reasoning. Prevents the agent from re-litigating settled questions.

### `FILE_CHANGES.md`: The Tracker
Every file touched, what changed, and when. Useful for generating diffs and understanding blast radius.

## Templates

See the [`templates/`](./templates/) folder for copy-paste starter files for each document type.

## Usage Pattern

**Starting a new ticket:**
1. Create `sessions/{feature-area}/{TICKET-ID}/`
2. Copy templates in
3. Fill `HANDOFF.md` with the task goal and initial context
4. Fill `SYSTEM_FACTS.md` with file paths and commands relevant to this ticket

**Starting a session on an existing ticket:**
Tell the agent:
```
Read sessions/{feature-area}/OVERVIEW.md, then sessions/{feature-area}/{TICKET-ID}/HANDOFF.md and SYSTEM_FACTS.md. Tell me when you're ready.
```

**Ending a session:**
Tell the agent:
```
Update HANDOFF.md with where we stopped and what's next. Update DECISION_LOG.md with any decisions made. Update FILE_CHANGES.md with files touched.
```

## Design Principles

- **OVERVIEW.md is read first, always.** Module rules must be loaded before any code is written.
- **HANDOFF.md stays under 200 lines.** Archive old context rather than letting it grow unbounded.
- **SYSTEM_FACTS.md is immutable during a session.** Only update it between sessions.
- **Artifacts are listed, not loaded.** The agent sees filenames, not contents, to avoid context bloat.

## License

MIT
