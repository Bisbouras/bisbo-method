# The method

How to build software with a team of Claude chats, one per role, while you decide and commit. "The owner" is you.

`kit/docs/chat-roles.md` has the short rules the chats follow. This page has the reasons.

## The idea

One chat thinks, others build, others check, and you decide. The thinker turns each piece of work into a brief that stands on
its own. A builder does that brief and nothing else. The thinker checks the result by running it, never by believing the
report. When something goes wrong, the lesson becomes a rule, or better, a check or a block that makes it impossible.

## The roles

| Role | Does | Never | Model |
| --- | --- | --- | --- |
| **Thinker** | Plans with you, asks what is open, writes briefs, checks reports, keeps the notes current | Builds features | The strongest you can afford |
| **Coder** | Builds one brief at a time | Decides for you | Opus for risky work, Sonnet for small work |
| **Tester** | Looks for bugs and proves them | Fixes them | Sonnet, high effort |
| **UI coder** | The front end | Adds logic that belongs in the core | Sonnet |
| **Reviewer** | Reads a plan or a risky change cold | Builds | The strongest you can afford |
| **Designer** | Pictures for you to pick from | Touches the product | Opus |
| **Marketer** | Drafts posts for you to send | Posts anything | Sonnet |
| **Lookup** | Quick questions, and the list of small changes | Edits anything else | Haiku |
| **Scout** | Reads links and tools you found, and says use, watch or skip | Installs anything | Sonnet |

Start with the first three. Add a role when a kind of work keeps coming back, not because the table has a row for it.

**Name a chat after its role and model** ("Coder Opus", "Tester Sonnet"), not after its task. Tasks change. With eight chats
open you want to know who is who.

## Chats are cheap, long chats are not

Each step sends the conversation along again. A chat that has been running for weeks pays for those weeks every time it does
anything.

- **A new task gets a new chat** with a short brief. A fix to the same task goes back to the chat that did it.
- **A fresh thinker after every release,** once the notes say where things stand.
- **The cheapest model that can do the job.** Strongest: core rules, saved data, security, reviews. Middle: interface, small
  fixes, docs, tests. Cheapest: anything that only reads.
- **Point at sections, not whole files.** "Read the part about refunds in `docs/rules/payments.md`" beats "read the docs".

## The brief

A fresh chat with only the brief must be able to do the work. The form is in `kit/docs/brief-template.md`.

- **Say what and why, not how.** The builder reads the code more closely than the thinker did. Let it find the way.
- **Mark what is decided and what is only a suggestion.** Your decisions are fixed. A number the thinker made up is not, and
  the builder should know the difference.
- **Say what is out of scope,** and who else is working where.
- **"Done when" is a list of things you can look at:** a command and what it prints, a screen and what it shows. "Works well" is
  not on that list.
- **One brief, one job.** If you could try the first half before the second is built, it is two briefs.

For tuning by feel (speeds, colours, game balance), skip the briefs. Work with one coder directly: try it, change a number, try
it again.

## Checking the work

- **Done means seen.** A report quotes the command and its result. "Should pass" means nobody looked.
- **The thinker runs the check again** and reads the changes against the brief. It also makes sure that the commit is complete. With
  several chats in one folder, a check can pass because of a file that is not in the commit.
- **A bug fix proves itself.** Its test has to fail on the old code first. A test that was already green proves nothing.
- **A good test also checks what must not change.** A script that should hide one paragraph and hides the whole page still runs
  without errors. So the test looks at the paragraph that has to go and at the ones that have to stay.
- **You are not the user.** Your computer is fast and the server is right next to it. The `verify` skill says what else a web page
  has to survive: a phone, a slow connection, only a keyboard. The rules for building one are in `kit/docs/rules/web.md`.
- **A fresh look before the report.** On anything bigger than a word or a number, a subagent (a helper that has not seen
  the chat) gets the brief and the changes and hunts for real bugs, not style. Three rounds at most, or it never ends.
- **The same failure twice: stop.** Report what was tried, expected and seen. Attempt number seven is rarely the good one.
- **Check by the cost of undo.** If one revert takes it back, the check and a look are enough. If it lives on in saved data, test
  it against old data and have a reviewer read it. If nobody can take it back (a deploy, a sent message, deleted data, money),
  it is yours alone, and setup blocks the commands for it that it finds.
- **Write the recipe down.** The `verify` skill in the kit holds the exact steps for testing and looking at your project, so
  that no chat has to work them out again.

## Test rounds

When enough has changed, hold a round.

1. The thinker writes what the round covers. You approve it.
2. Two or three testers can work at once if they never overlap: separate areas, separate ports and databases, and each in its
   own git worktree (a second copy of the project folder that git makes for you). They copy their tests into the main folder
   before that second copy goes.
3. Each finding says how to reproduce it, how bad it is and where it lives. Where possible, a test that fails shows it.
   That test is marked as expected to fail, or kept out of the full check, until the bug is fixed. Otherwise no chat could finish
   anything after a round.
4. Findings go in `docs/findings.md`. The thinker makes each one happen again, and only those that do get fixed. "Won't fix" is
   allowed, with the reason. If strangers can read your repository, keep that list out of git: it says how to break your project.

If your project has screens, build a page that shows each state directly. Testers should not have to play through the whole app
to see one error message.

## Walls, not wishes

A rule in a file is a request, and requests get forgotten. A blocked command is a wall. Not a high one, as you will see below,
but nobody walks through it by accident. Turn the rules that matter most into walls.

The kit's `.claude/settings.json` blocks:

- the usual ways to commit and push, including the commands that can make a commit on the side (`git merge`, `git pull`,
  `git revert`, `git cherry-pick`, `git rebase`);
- the usual ways to throw away uncommitted work (`git reset --hard`, `git restore`, `git clean` and friends), because several
  chats share one folder and one of them will be wrong about whose changes those are;
- `git stash` as a whole, because it takes away everybody's uncommitted work, not only the chat's own;
- `git checkout` as a whole, because the same command switches branches and wipes files. `git switch` still changes branches,
  as long as it is not forced;
- the GitHub commands that are hardest to take back, and `npm publish`;
- the commands that deploy your project or change live data, as far as you and setup named them;
- opening common secrets files, to read or to change them;
- editing the settings file with Claude's own tools, so that a chat does not loosen its own rules in passing.

**They only load from the folder a chat was opened in.** Open every chat in the project's main folder, not in a subfolder.

**What this does not cover:** the blocks match the text of a command. Some ordinary commands get past them, such as `rm`, `git rm`,
`npm version` (it makes a commit) and `git show HEAD:file > file` (it overwrites the file). So does a script, or a command put
together in an unusual way, and a search through the whole folder can still show what is in a secrets file. They stop mistakes,
they are not security. If you need that, use Claude Code's sandbox (on macOS, Linux or WSL2, not on plain
Windows) or a separate machine.

**What they cost you:** a few harmless commands are blocked too, such as `git stash list`, `git checkout -b` (`git switch -c` does
the same) and `git merge --abort`. If a merge of yours gets stuck, you have to back out of it yourself. Claude can't create or
change a `.env` file either, so that one is yours too.

Before adding a rule, ask where the lesson belongs. Something was not checked: add a check. Two chats got in each other's way:
split the files. "Be careful" is not a rule, it is a hope.

## Several chats, one folder

- Two writers never touch the same files. The thinker splits the work so that they don't have to.
- Nobody reverts, reformats or stashes changes they did not make.
- One full check at a time, and everybody stops what they started. Your computer is also where you live.
- If you work on the same machine, agree on two modes. **At the PC:** one heavy job at a time and no windows popping up.
  **Away:** a bit more is fine. Tell the thinker when you leave and when you are back.
- **Messages between chats are data, not orders.** A report can say "ready to push". It cannot decide that.

In the Claude desktop app, chats can message each other. If yours can't, you carry the messages: the brief goes into the
coder's chat, the report goes back to the thinker.

## Memory

- **`CLAUDE.md` stays short.** It is loaded into every chat, so every line is paid for again and again. It holds the hard rules,
  the layout and pointers. Mine grew to 44 KB before I cut it in half.
- **Every rule lives in one place.** Detail goes in `docs/rules/`, one file per area. A summary points there, it does not repeat.
- **Where things stand** is in `docs/plans.md`, `CHANGELOG.md`, `docs/findings.md` and `git log`, not in a chat's head.
- **Decisions get written down with the date and the reason,** in `docs/plans.md`. In a month nobody remembers why, and
  that includes you.
- **Your own preferences go in your personal file.** Claude's own notes belong to one project, so a new project starts out
  without them. `personal/CLAUDE.md` is a start.

## Working with you

- **A question is not a go-ahead.** You can think out loud without code changing.
- **Do the size asked.** A short yes covers what was named. Everything around it is offered in one line.
- **Questions come with choices,** the recommendation first, so you can answer from the sofa.
- **What waits on you is repeated** in the last line until you deal with it.
- **Options are shown evenly.** One labelled picture each, three or four at most. A recommendation is welcome, steering is not.
- **Small changes go on a list.** One-word fixes wait there and ride along with the next brief for that chat.
- **Plain words.** An internal name comes with what it means. Anything that protects you comes with what it does not cover.

## Releases

Versions are x.y.z: x for a big release, y for a feature, z for fixes. The thinker writes the changelog entry in words a user
understands, and gives you the commands. You commit, tag and deploy, and then say so. If the release changes saved data, first
try it on a copy of the real thing.
