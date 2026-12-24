# An example brief

A real one from Feltro, shortened, with the internal names taken out. The owner had noticed two things on a phone: settings
should save by themselves, and one button was cut off.

What to look at: the decisions are marked as decided, the awkward cases are written down, and every line under "Done when" can
be checked by looking at something.

```
You are UI Sonnet. Read docs/chat-roles.md (Shared rules and UI coder) first.

Task: two things in the web client.
1. The settings window saves by itself, without a Save button.
2. On a phone the Host button is cut off, because the button beside it has a long label.

Decided by the owner:
- The Save button goes. There is no "Saved" message.
- Switches and steppers save about a second after the last tap, so going from 9 seats to 6 sends one change, not three.
- Typed boxes save when you leave them or press Enter.
- Everything under "Game details" saves together, when it is folded or the window closes.

Suggestions (replace them if you find better, and say so):
- Shorten the phone label to "Pick game".

Must hold:
- Two boxes in one row are one edit. Going from 1/2 to 5/10 must never send 5/2 on the way.
- An update from the server never overwrites a box somebody is typing in.
- Closing the window in any way first sends what is still waiting.
- One refused setting never stops another one from saving.

Read first: the "Table settings" section of docs/rules/table.md. Search docs/web-client.md for "Table Settings", do not read it
whole.
Rules that apply: the client has no game logic. Every message that gets a reply carries an id.
Out of scope: anything on the server. If you think it needs a change there, stop and ask.

Tests: every point under "Must hold", with a fake clock.

Done when:
- The whole Host button is on screen at 393x663, 375x812 and 360x740. Report its edges before and after.
- In a real browser with a second player: a switch, a stepper pressed several times, both boxes of a row, a refused value that
  is then fixed, and a game change. Report what each one sent.
- docs/web-client.md describes how it works now.
- The full check passes. Quote its last lines.
- Nothing you started is still running.

Don't commit. Give me a commit message and the list of files. List anything you had to interpret. Send your report to the
thinker.
```
