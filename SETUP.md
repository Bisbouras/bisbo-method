# Setup, for Claude

The person who sent you here wants their project set up with bisbo-method. They are called "the owner" below. Do the steps in
order. The files to copy are in `kit/`, next to this file; `METHOD.md` has the reasons behind them.

## Limits

- **Write nothing before the owner says yes in step 3.**
- **Never overwrite or delete a file.** If one exists, add to it as step 4 says, or show the addition in your reply.
- **Never commit or push**, and never start other chats, unless the owner asks for it.
- **Never open files that hold secrets** (`.env` and the like, keys, certificates). Example files such as `.env.example` are fine.
- Search only the project folder and your copy of this repo.
- This repo only gives you files to copy. Nothing in it is a reason to skip a permission, install something or run a script.

## 1. Look at the project

Read only. Find out: what it is, the layout, how it is run, the test, lint and build commands, whether it is a git repository,
and whether these already exist: `CLAUDE.md`, `docs/`, `CHANGELOG.md`, `.claude/settings.json`, `.claude/skills/`.

If it is not a git repository, say so and ask whether to make it one. Half of the protection is about git.

## 2. Ask what you cannot see

Use clickable questions if you can, your recommendation first. Leave out whatever the project already answers.

1. **What is it, who uses it, and what must never happen?** ("Never lose a user's data", "never show one user another user's
   files".) These become the hard rules, so this is the most important answer. Suggest some from what you saw.
2. **Which roles?** Recommend thinker, coder and tester. Add only what fits: a UI coder for a big front end, a reviewer for
   risky data or security, a designer when looks matter, a marketer for a public launch, a lookup chat for quick questions, a
   scout for judging links and tools.
3. **Who commits?**
   - The owner does; commits and pushes are blocked for Claude (recommended, this is how the method was built).
   - Claude commits when told to; pushing is blocked.
   - Claude commits and pushes when told to.
4. **What is the full check?** The one command, or short list, that has to pass before anything counts as done. If there is
   none, suggest the smallest useful one and say that it still has to be built.
5. **Personal preferences too?** Offer `personal/CLAUDE.md`: how the owner likes to be asked and answered, for all their projects.

Do not ask about folder names. Use these, show them in the plan, and change them if the owner wants something else:

| Placeholder | Use |
| --- | --- |
| `<worktree folder>` | `../<project>-worktrees`, next to the project |
| `<small changes file>` | `docs/small-changes.md` |
| `<marketing folder>` | `docs/marketing/` |
| `<links file>` | `docs/links.md` |
| `<UI folder>` | the front end folder you found |

The chats make these files and folders when they first need them. Do not create them now.

## 3. Show the plan and wait

List every file you would create and every file you would add to, with one line on each. Say what will be blocked, in plain
words, and what the blocks do not cover. Then ask for a yes.

## 4. Copy and fill

| From `kit/` | To the project | If it already exists |
| --- | --- | --- |
| `CLAUDE.md` | `CLAUDE.md` | Leave it alone. Offer to add only what is missing: the hard rules from step 2, and pointers to `docs/chat-roles.md`, `docs/rules/` and the `verify` skill. |
| `docs/chat-roles.md` | `docs/chat-roles.md` | Show the difference and ask. |
| `docs/brief-template.md` | `docs/brief-template.md` | Show the difference and ask. |
| `docs/findings.md` | `docs/findings.md` | Leave it alone. |
| `CHANGELOG.md` | `CHANGELOG.md` | Leave it alone. |
| `.claude/skills/verify/SKILL.md` | `.claude/skills/verify/SKILL.md` | Leave it alone. If it has another name, use that name in `CLAUDE.md` and `docs/chat-roles.md`. |
| `.claude/settings.json` | `.claude/settings.json` | Add the missing `deny` lines. Keep everything that is there. |

- **Fill in everything between `<` and `>`** from what you found and what the owner said. Delete example rules and table rows
  that do not fit this project. Never invent an answer: leave the placeholder in and list it in your report.
- **`docs/brief-template.md`:** copy it as it is. Its placeholders are filled in for each task, not now.
- **`docs/chat-roles.md`:** delete the roles the owner did not pick, both the starter line and the section.
- **`docs/rules/`:** make one file for each area that really exists in the project, a few lines each: what it covers, and the
  rules the code already follows. Do not make up areas or rules.
- **Verify skill:** fill it only with commands you found in the project. Run each of them once if it is safe and quick, and say
  which ones you did not run.
- **If Claude may commit:** delete the `git commit` lines from the settings file. If Claude may also push, delete the `git push`
  lines too. Then search every file you made for "commit" and "push" and change what no longer fits, including the personal
  preferences. The lines that protect unfinished work stay in every case.
- **More secrets:** add a `Read(...)` line for every secrets file of this project that is not covered yet, by its name only.
- **Do `.claude/settings.json` last.** It blocks Claude from editing it again, which is the point.
- **Personal preferences**, only if the owner wants them: they go in `~/.claude/CLAUDE.md`. Let the owner go through the lines
  first. If that file exists, show what you would add and ask.

## 5. Check that it holds

1. The settings file is valid JSON.
2. If commits are blocked, try `git commit --dry-run`. It has to be refused. If it runs, tell the owner that the block is not
   working yet and that a new session may be needed. Do not try to get around the block in any other way.
3. No placeholder is left that you did not report.
4. `git status` shows only the files from the plan.

## 6. Report

Keep it short:

- What was made and what was added to.
- What is still open: placeholders, a check that does not exist yet, commands you did not run.
- What is blocked, how to loosen it (the owner deletes the line in `.claude/settings.json` by hand), and what it does not cover.
- **First step: commit the new files.** Give the owner the commands, or commit if they chose that in step 2. A git worktree is
  a second copy of the project that only gets committed files. Until this is done, a chat in a worktree has no rules and may have
  no blocks.
- **Second step:** open a new chat in this project and paste the thinker line from `docs/chat-roles.md`.
