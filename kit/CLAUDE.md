# <Project name>

<One paragraph: what it is, who uses it, and the one or two things that must never happen.>

This file is loaded into every chat, so keep it under 200 lines. It holds the hard rules, the layout and pointers. The detail of
each area lives in `docs/rules/`, one file per area. Every rule lives in one place: a summary points there, it does not repeat.

How the chats work together: `docs/chat-roles.md`.

## Layout

| Path | What |
| --- | --- |
| `<folder>` | <what lives there> |
| `docs/rules/` | The detail of every area. |
| `docs/chat-roles.md` | How the chats split the work. |
| `docs/plans.md` | What comes next, and what was decided. |
| `docs/findings.md` | Every bug the testers found, and what happened to it. |
| `CHANGELOG.md` | What changed in each version. |

## Hard rules

<The few rules that do real damage when broken, each with its reason. For example:>

- **<Private data never leaves the server.>** <Which data, and the one function that decides what gets sent.>
- **<Old data keeps working.>** <What happens to saved files or records when the format changes.>
- **Never read or print secrets** (`.env` files, keys, certificates). Common ones are also blocked in `.claude/settings.json`.
- **Claude does not commit or push.** The owner does.

## Where the detail lives

| File | What |
| --- | --- |
| `docs/rules/<area>.md` | <the area> |

Read the section you work on before you change it, and change the rule there if it no longer holds.

## Testing

<What needs tests and where they live.> Put the most tests where a bug would cost the most. A test never waits without a limit.

How to test and look at the running project: the `verify` skill (`.claude/skills/verify/SKILL.md`). Use it before you call
anything done.

## Commands

| What | Command |
| --- | --- |
| Install | `<command>` |
| Run | `<command>` |
| Test | `<command>` |
| Full check | `<command>` |
