# bisbo-method

**Run Claude like a small, focused company. Stay in control of all important decisions, without slowing down progress.**

Let one Claude chat do everything and it will plan the work, build it, mark its own homework and tell you it went great.

This splits the job up. One chat plans with you. Others build. Others try to break what was built. Nothing is finished until
someone saw it work. And unless you choose otherwise, the commits are yours: the usual commands for committing and pushing are
blocked for Claude.

I build [Feltro](https://feltro.club) this way, a free play-money poker site for friends: 255 commits, 48 versions and about
150 logged findings so far, with more lines of tests than lines of code. A lot of the rules in here exist because something went
wrong once.

## Start

You need [Claude Code](https://code.claude.com/docs/en/quickstart), in the desktop app or the terminal, and
[git](https://git-scm.com/downloads). The free Claude plan does not include Claude Code.

Read [`SETUP.md`](SETUP.md) first, because that is what your Claude is going to follow. Do that with any stranger's repo,
including mine. Then open your project's main folder in Claude Code and paste this:

```
Clone https://github.com/Bisbouras/bisbo-method into a temporary folder, read its SETUP.md, and set up this project with it.
```

Claude looks at your project, asks you a few questions, shows you what it wants to add, and waits for your yes. It never
overwrites a file you already have, and it only commits if you tell it to.

There is no code in here: only text files, and one settings file that does nothing but block things.

## How it works

```mermaid
flowchart TB
  You(["You<br/>decide and commit"]) <--> T["Thinker<br/>plans, writes briefs, checks"]
  T -- brief --> C["Coder<br/>builds"]
  T -- brief --> Q["Tester<br/>tries to break it"]
  C -- report --> T
  Q -- findings --> T
```

1. You tell the **thinker** what you want. It asks about everything that is still open.
2. It writes a **brief**: the goal, the limits, and a "Done when" list of things that can be checked.
3. A fresh **coder** chat gets the brief, builds it, and reports what it saw, not what it hopes.
4. The thinker runs the checks itself and reads the changes against the brief.
5. You get a commit message and a list of files. You commit.
6. Now and then a **tester** goes looking for bugs. It never fixes them, so it is never judging its own work.

Start with those three. The kit has more roles for when you need them: UI coder, reviewer, designer, marketer, scout, and a
cheap lookup chat for quick questions (mine is called the Luddite).

Here is [what a brief looks like](examples/brief.md), and here is [the whole method](METHOD.md). How I let it work through the
night is in there too, under [Worth a try](METHOD.md#worth-a-try).

## Ask for more than you would do yourself

The thorough version of a job is the one you normally skip. Now it is a few briefs.

I wanted to tune the animations in Feltro. On my own I would play a few hands and change whatever annoyed me. Instead I asked for
every single one on a page: 83 animations and pauses, 140 short clips, and under each one Keep, Faster, Slower, Change or Remove.
No player will ever see it. Making it already turned up three bugs.

The work can be as big as you like. The part you have to look at should stay small.

## One bug, four chats

A tester broke Feltro's saving on purpose and found that if you deleted your account right then, your table stayed open with
nobody in charge. A coder fixed it, and it went live. Then a reviewer, who had not seen the coder's report, read the code: at a
quiet table, the fix did nothing. The hole got closed, and another tester went over it all again and found nothing. It took about
a day.

In one chat, it would probably have ended at "fixed".

## Rules that earned their place

| Rule | What happened |
| --- | --- |
| **Do the size asked.** | Claude offered to block some risky commands. I said "add the blocks sure". I got 146 rules and edits to four other files. |
| **Stop what you started.** | A stuck test run kept a processor core busy for a day. Then it happened again. |
| **Never search the whole disk.** | A search for one lost script went through every drive for most of a day, long after everyone had stopped waiting for it. |
| **New task, new chat.** | One chat had run for so long that it dragged about 549,000 tokens of old conversation into every step. |
| **Repeat what waits on me.** | A coder's question got buried in a long message, then forgotten for three replies. The coder sat there politely. |
| **Nobody reads a question in its own chat.** | A designer had finished and asked me to pick. The question stood in its own chat for 45 minutes while the thinker told me that nothing was waiting on me. |
| **Walls, not wishes.** | "Never read the secrets file" was a polite request for weeks. Now it is a blocked permission. |
| **I commit.** | "Let's commit" meant "give me the message". Claude heard "go". |

## What it costs

Less than you would think. Early on, one big test round plus one big plan ate about a quarter of my weekly limit on Max, so now
every job gets the cheapest model that can do it. That 549,000-token chat helped burn a whole 5-hour limit on Pro, so now every
new task gets a new chat. Since then I rarely think about my limit, even with several chats running.

That is on Max. On a small plan, start with a thinker and one coder.

## What it does not do

- **It is not for tiny jobs.** To change one button, just ask Claude to change the button.
- **The blocks stop accidents, not a determined chat.** They match the text of a command, and there are ways around that.
- **It does not take the blame.** If something you release is broken, that is on you, not on Claude.
- **It does not know if your thing is any good.** It can show that the button works. Whether anyone wants the button is on you.
- **It is used on my projects, not proven on yours.** That means a web app and a game that is still being built, one person
  deciding, on Windows, in the Claude desktop app. A few friends have used it for projects of their own too. The terminal should
  work too, but I have not tested the method there.
- **Some of it is new.** I have worked with role chats since November 2026. The blocks, the "Done when" list and a few other
  rules only joined in late December, so they have seen much less use.

## What is in the box

| File | What it is |
| --- | --- |
| [`SETUP.md`](SETUP.md) | What Claude follows to set up your project. |
| [`METHOD.md`](METHOD.md) | The whole method, with the reasons. For you. |
| [`examples/brief.md`](examples/brief.md) | A real brief, shortened. |
| [`kit/`](kit) | The files that get copied into your project and filled in. |
| [`personal/CLAUDE.md`](personal/CLAUDE.md) | How you like to be spoken to and asked. Optional, for all your projects at once. |

Prefer doing it by hand? Copy what is inside `kit/` into your project, including the hidden `.claude` folder, and fill in
everything between `<` and `>`. Leave `docs/brief-template.md` as it is, that one gets filled in for each task. Leave out
`docs/rules/web.md` if your project has no web pages. Step 2 of [`SETUP.md`](SETUP.md) has the folder names to use, and step 4
says what to put in `.gitignore` and which two commands to allow for the lock folder.

## How to remove it

There is nothing to uninstall, it is all plain files in your project. If you already had one of these files, take out only what
setup added.

1. **Undo the blocks yourself,** in `.claude/settings.json` (or `settings.local.json`): delete the lines under `deny` that came from
   here, and the ones under `allow` about the lock folder. Claude can't do it for you, that file is blocked too.
2. **Delete what you don't want to keep:** `docs/chat-roles.md`, `docs/brief-template.md`, `docs/plans.md`, `docs/findings.md`,
   `docs/rules/`, `.claude/skills/verify/` and `CHANGELOG.md`.
3. **Clean up `CLAUDE.md`:** take out the lines that point to files you deleted.
4. **If you took the personal preferences,** they are in `~/.claude/CLAUDE.md`, and they count for all your projects.

## Credits

I did not come up with all of this. These people had some of the ideas first, and their posts are worth reading:

- [m4lka, "Harness, Loops, Graphs"](https://x.com/m4lkxx/status/2114338456750997922): walls instead of wishes, checking by the
  cost of undo, stopping after the same failure twice, and proving a bug fix on the old code first.
- [Boris Cherny, who created Claude Code](https://x.com/bcherny/status/2135821781680509089): a written recipe for testing, briefs
  that say what and not how, and a fresh look before the report.
- [beamnxw](https://x.com/beamnxw/status/2132619201038680210): the "Done when" list.
- [marfin](https://x.com/marfinxx/status/2135348553409036761): name the worst flaw in a picture, then fix it.

They have nothing to do with this repo, so blame me for the rest.

## Licence

[MIT](LICENSE). Take it, change it, make it yours. This is an independent project, not made or endorsed by Anthropic.
