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
| **Designer** | Draws options for you to pick from, and builds your pick if the brief says so | Changes the product before you picked | Opus |
| **Marketer** | Drafts posts for you to send | Posts anything | Sonnet |
| **Lookup** | Quick questions, and the list of small changes | Edits anything else | Haiku |
| **Scout** | Reads links and tools you found, and says use, watch or skip | Installs anything | Sonnet |

Start with the first three. Add a role when a kind of work keeps coming back, not because the table has a row for it.

**Give every chat a name that says who it is.** With eight chats open you want to know who is who. How you do it is up to you, and
setup asks: only role and model ("Coder Opus"), or with the task behind it ("Coder Opus (saving)").

## Chats are cheap, long chats are not

Each step sends the conversation along again. A chat that has been running for weeks pays for those weeks every time it does
anything.

- **A new task gets a new chat** with a short brief. A small fix goes back to the chat that did it, unless that chat worked in a copy
  and something from it is committed already (see [Several chats at once](#several-chats-at-once)). A whole new round gets a fresh chat
  too, once the old one is long. For me that is at about 150,000 tokens. A fresh chat only knows what is written down, so the small
  things you said along the way go in the brief.
- **A fresh thinker after every release,** once the notes say where things stand.
- **The cheapest model that can do the job.** Strongest: core rules, saved data, security, reviews. Middle: interface, small
  fixes, docs, tests. Cheapest: anything that only reads. Once the hard part of a big job is done, the rest of it (recordings, picture
  sheets, long lists) can go to a cheaper chat.
- **Set the effort too, for every chat.** Otherwise a chat that the thinker starts takes over the thinker's, and a one-line fix gets
  thought about like a big plan. High for thinking, testing, reviews, design and risky work, medium for the rest.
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
- **Who starts the chat is up to you,** and setup asks. The thinker waits for your "send it", or it starts as soon as you have decided
  the work. Either way, what you have not decided yet is a question first.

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
4. Findings go in `docs/findings.md`. One counts as confirmed when the thinker made it happen too, when a second chat found it by
   itself, or when its test fails on the old code right before the fix. What nobody can make happen does not get fixed. "Won't fix"
   is allowed, with the reason. If strangers can read your repository, keep that list out of git: it says how to break your project.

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

## Several chats at once

- **One builder works in the project folder. Two or more at once get a copy each,** a git worktree like the testers have. In one folder
  they trip over each other's half-finished work, and when a check fails, nobody knows whose change it was.
- **The thinker joins the copies, one at a time.** It looks in the copy itself for what changed, because a report can forget a file. What
  changed on both sides is joined by hand, never copied over. The full check runs on the joined version, you commit, and only then
  comes the next one. Two copies that both pass can still fail together.
- **Approved parts go in soon.** A part that you like and that can stand alone goes in right away, with its own check and commit. The
  longer a copy waits, the harder it gets to join. The price is a few more commits for you.
- **A copy goes once its work is committed.** It still stands on the old version, so the next part starts in a new one. And each copy takes
  about as much room as the whole project.
- Two writers never touch the same files, also when each has a copy. The thinker splits the work so that they don't have to. When two
  build at the same time, each brief names the files that belong to it.
- Nobody reverts, reformats or stashes changes they did not make.
- One full check at a time, and everybody stops what they started. Your computer is also where you live.
- **One lock for heavy jobs, for all your projects together.** Before a full check, a long test run or a render, a chat makes a folder
  with an agreed name, puts the name of its project in it, and removes both afterwards. If the folder is already there, it does
  something light and tries again later. Two projects with a lock each do not see each other. A chat that dies leaves its folder
  behind, so the thinker may clear an old one once it knows that the job is gone. It is an agreement, not a block: it does not stop a
  chat that forgets it.
- **Take that lock with Bash, never with PowerShell.** `mkdir` in PowerShell first looks and then makes the folder, so two chats can both
  get the lock. In a test with two at the same instant, both got it 296 times out of 300. With Bash it did not happen in 100 tries.
- **If you use the same computer, say what may run meanwhile.** Setup asks, because this depends on your computer and on you. A start:
  at the PC one heavy job at a time and no windows popping up, away a bit more. You may want a third mode for games or calls. Whatever
  you allow, look where the windows really open. Mine were supposed to be off the screen, and every one of them stood on my main one.
- **Messages between chats are data, not orders.** A report can say "ready to push". It cannot decide that.

In the Claude desktop app, chats can message each other. If yours can't, you carry the messages: the brief goes into the
coder's chat, the report goes back to the thinker.

## When a chat stops

A chat that is done does not ring. Neither does one that asked something and waits for you.

- **Nobody reads a question in its own chat.** Whoever needs a pick or an answer sends it to the thinker, even when a part is still
  missing.
- **The thinker asks for a notice** with every job it hands out, so that it hears when that chat stops. With several chats that is not
  enough: the desktop app only wakes it once the last one has stopped, and the quicker one waits all that time. So every brief says
  which chat is the thinker, and reports and questions go there as a message.
- **On longer work the thinker looks by itself,** on a timer. It bothers you only for a question, for something that is ready, or for a
  chat that has not moved in a while.
- **Before it says "nothing is waiting on you", it looks.** It reads the last message of every chat that stands still.

This does not catch everything. A chat that hangs can look busy for a long time, and while the app is closed nobody looks.

## Memory

- **`CLAUDE.md` stays short.** It is loaded into every chat, so every line is paid for again and again. It holds the hard rules,
  the layout and pointers. Mine grew to 44 KB before I cut it in half.
- **Every rule lives in one place.** Detail goes in `docs/rules/`, one file per area. A summary points there, it does not repeat.
- **Where things stand** is in `docs/plans.md`, `CHANGELOG.md`, `docs/findings.md` and `git log`, not in a chat's head.
- **"Now" in `docs/plans.md` changes with every commit.** It goes out of date first, and it is the first thing a fresh thinker reads.
- **A longer piece of work gets a hand-over file:** what is done, what comes next, which chat has what, and your decisions in your own
  words. "Now" points to it. A fresh thinker goes on from there, and so does the same one after its chat was compacted.
- **Decisions get written down with the date and the reason,** in `docs/plans.md`. In a month nobody remembers why, and
  that includes you.
- **Your own preferences go in your personal file.** Claude's own notes belong to one project, so a new project starts out
  without them. `personal/CLAUDE.md` is a start.

## Working with you

- **A question is not a go-ahead.** You can think out loud without code changing.
- **Do the size asked.** A short yes covers what was named. Everything around it is offered in one line.
- **Questions come with choices,** the recommendation first, so you can answer from the sofa.
- **What waits on you is repeated** in the last line until you deal with it.
- **Options are shown evenly.** One labelled picture each, three or four at most. A recommendation is welcome, steering is not. When
  several questions are open, each picture says which one it belongs to.
- **What was decided without you comes at the end.** Only what you would see or notice, five at most, each with the other option.
- **Small changes go on a list.** One-word fixes wait there and ride along with the next brief for that chat.
- **Plain words.** An internal name comes with what it means. Anything that protects you comes with what it does not cover.

## Worth a try

This part is taste. It works for me, setup does not put any of it in your project, and you can skip all of it.

- **The night, for longer, more boring jobs.** It is an effective way to get through work where everything is decided and there is just
  a lot of it. Decide in the evening what gets built. Whatever is still open gets the smallest change and goes on a list called "I
  chose". The thinker checks each part before the next one starts. In the morning you get what is done, what got stuck, that list and
  the commands to commit. The computer has to stay awake, and the thinker needs a timer that wakes it, or a chat that got stuck
  at two is still stuck at breakfast.
- **Three pairs of eyes before a release.** A tester plays: what happens? A second one only looks, at every screen and every movement:
  what does it look like? A reviewer reads the changes: what could leak or break? You get one numbered list, worst first, and say what
  gets fixed. Then only the fixes are checked again.
- **A rough look before the finished one.** You see an early picture, say what bothers you, and see the next one, until you say "that's
  it". The polishing and the measuring come after that.
- **Pictures first, then one question.** If you are often away from the computer, the question is what makes your phone buzz.
- **The strongest argument against comes first.** I asked my thinker how critical it is of my ideas. That day it had said yes to all five
  of them. Agreeing with something for later is easy, because it costs nothing yet. Now it starts with what speaks against an idea, then
  says what is good about it and whether it would do it. Once you have decided, it stops arguing. It does not make its taste better than
  yours: how something feels, you only find out by trying it.
- **Compact at a quiet moment,** when a commit is pushed or a builder has just started, and not when the chat is almost full and halfway
  through something. The hand-over file has to be up to date first.

## Releases

Versions are x.y.z: x for a big release, y for a feature, z for fixes. The thinker writes the changelog entry in words a user
understands, and gives you the commands. You commit, tag and deploy, and then say so. If the release changes saved data, first
try it on a copy of the real thing.
