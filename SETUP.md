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
who commits to it, and whether these already exist: `CLAUDE.md`, `.claude/CLAUDE.md`, `AGENTS.md`, `docs/`, `CHANGELOG.md`,
`.gitignore`, `.claude/settings.json`, `.claude/skills/`.

- **Is this chat in the project's main folder?** If it was opened in a subfolder, stop, and ask the owner to open a new chat in
  the main folder and start again there. The blocks only load from the folder a chat was opened in.
- **Is it a git repository?** If not, say so and ask whether to make it one. Half of the protection is about git.
- **Does git leave the secrets files alone?** Go by their names, do not open them. `git check-ignore <file>` says whether one is
  ignored, `git ls-files` whether one was already committed. If one was, tell the owner now. `.gitignore` does nothing for a
  file git already follows: `git rm --cached <file>` stops that and keeps the file on disk. It stays in the history, so if it
  holds real secrets, they have to be replaced.
- **Does any subfolder have its own `AGENTS.md`?** Step 4 needs to know.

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
4. **Does anyone else work in this repository?** The blocks in `.claude/settings.json` get committed, so they would hold for
   everybody's Claude. If there are others, recommend blocks that only hold for the owner (step 4 says how).
5. **What is the full check?** The one command, or short list, that has to pass before anything counts as done. If there is
   none, suggest the smallest useful one and say that it still has to be built.
6. **Personal preferences too?** Offer `personal/CLAUDE.md`: how the owner likes to be asked and answered, for all their projects.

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

List every file you would create and every file you would add to, with one line on each, `.gitignore` included. Say what will be
blocked, in plain words, and what the blocks do not cover. Then ask for a yes.

## 4. Copy and fill

| From `kit/` | To the project | If it already exists |
| --- | --- | --- |
| `CLAUDE.md` | `CLAUDE.md` | Leave it alone. Offer to add only what is missing: the hard rules from step 2, and pointers to `docs/chat-roles.md`, `docs/plans.md`, `docs/rules/` and the `verify` skill. |
| `docs/chat-roles.md` | `docs/chat-roles.md` | Show the difference and ask. |
| `docs/brief-template.md` | `docs/brief-template.md` | Show the difference and ask. |
| `docs/plans.md` | `docs/plans.md` | Leave it alone. If the project keeps its plans in another file, use that name in `CLAUDE.md` and `docs/chat-roles.md` and skip this one. |
| `docs/findings.md` | `docs/findings.md` | Leave it alone. |
| `CHANGELOG.md` | `CHANGELOG.md` | Leave it alone. |
| `.claude/skills/verify/SKILL.md` | `.claude/skills/verify/SKILL.md` | Leave it alone. If it has another name, use that name in `CLAUDE.md` and `docs/chat-roles.md`. |
| `.claude/settings.json` | `.claude/settings.json` | Add the missing `deny` lines. Keep everything that is there. |

- **A new repository, if the owner wanted one:** run `git init`. Before you copy anything, write a `.gitignore` with the secrets
  files, installed packages and build output that this project has or will have.
- **A repository that was already there:** if git does not ignore a secrets file yet, add it to `.gitignore`. If git ignores one
  of the files you made (`git check-ignore -v <file>`), tell the owner: an ignored file never reaches a worktree.
- **`AGENTS.md` but no `CLAUDE.md`:** make `@AGENTS.md` the first line of the new `CLAUDE.md`, and do not repeat what it says.
  Claude reads `AGENTS.md` by itself only while there is no `CLAUDE.md`, so without that line the project loses its instructions.
  The line only brings back the main one. If subfolders have their own, tell the owner to type `/config` and set **Project
  instructions** to `claude-md-and-agents-md`. Only the owner can set that.
- **`.claude/CLAUDE.md`:** if the project keeps it there, that is its `CLAUDE.md`. Do not make a second one.
- **Other people in the repository:** put the blocks in `.claude/settings.local.json`, make sure git ignores that file, and
  use that name where the other files say `.claude/settings.json`. Nobody else gets the blocks then, so leave two
  things out of `CLAUDE.md`: the line about committing, and the sentence that says secrets are also blocked. In
  `docs/chat-roles.md`, say that the blocks only hold for the owner. Tell the owner that on Windows a chat in a worktree may have
  no blocks either.
- **Fill in everything between `<` and `>`** from what you found and what the owner said. Delete example rules and table rows
  that do not fit this project. Never invent an answer: leave the placeholder in and list it in your report.
- **`docs/brief-template.md`:** copy it as it is. Its placeholders are filled in for each task, not now. Only the "Don't commit"
  line changes, if Claude may commit.
- **`docs/chat-roles.md`:** delete the roles the owner did not pick, both the starter line and the section.
- **Failing tests, in the tester's section:** write down how this project marks a test that is expected to fail, for example
  `it.fails` in Vitest, `it.failing` in Jest or `xfail(strict=True)` in pytest. If its test tool has nothing like that, pick a file
  name ending, and say in the report that the full check still has to leave those files out.
- **`docs/rules/`:** make one file for each area that really exists in the project, a few lines each: what it covers, and the
  rules the code already follows. Do not make up areas or rules.
- **Verify skill:** fill it only with commands you found in the project. Run each of them once if it is safe and quick, and say
  which ones you did not run.
- **If Claude may commit:** leave the `git` lines with `commit`, `merge`, `pull`, `revert`, `cherry-pick` and `rebase` out of the settings
  file. If Claude may also push, leave out the `git push` ones too. Then search every file you made for "commit", "push", "pull" and
  "merge" and change what no longer fits, including the personal preferences. The lines that protect unfinished work stay in
  every case. In `docs/chat-roles.md`, "Never commit or push" becomes: "Commit only when the owner says so, each time. Name your
  own files in the command. Never `git add .`, `git add -A` or `git commit -a`: they take other chats' unfinished work along."
- **No git, because the owner does not want it:** skip step 5.4 and the first step in the report. Say that worktrees will not
  work, and that there is no history to go back to when something goes wrong.
- **More secrets:** add a `Read(...)` line for every secrets file of this project that is not covered yet, by its name only.
- **Do the settings file last.** It blocks Claude from editing it again, which is the point.
- **Personal preferences**, only if the owner wants them: they go in `~/.claude/CLAUDE.md`. Let the owner go through the lines
  first. If that file exists, show what you would add and ask.

## 5. Check that it holds

1. The settings file is valid JSON.
2. Try `git stash list`, and `git commit --dry-run` too if commits are blocked. They change nothing, and Claude Code has to refuse
   them. If one runs, check first that this chat was opened in
   the project's main folder. If it was, tell the owner that the block is not working yet and that a new session may be needed.
   Do not try to get around the block in any other way.
3. No placeholder is left that you did not report.
4. `git status` shows only the files from the plan. In a new repository it shows everything, so go by the names there.

## 6. Report

Keep it short:

- What was made and what was added to.
- What is still open: placeholders, a check that does not exist yet, commands you did not run.
- What is blocked, how to loosen it (the owner deletes the line in the settings file by hand), and what it does not cover.
- **First step: commit the new files.** Give the owner the commands. If they chose in step 2 that Claude may commit, show the
  files and the message and ask first. A git worktree is
  a second copy of the project that only gets committed files. Until this is done, a chat in a worktree has no rules and may have
  no blocks.
  - In a repository that was already there, name every file in the `git add` command. Never `git add .`, because that takes the
    owner's unfinished work along.
  - In a new repository the first commit holds the whole project. Run `git add --dry-run .` first and read the list: no secrets, no
    installed packages. Show the owner anything you are not sure about. If git has no name or email yet, say how to set them.
- **Second step:** open a new chat in this project and paste the thinker line from `docs/chat-roles.md`.
