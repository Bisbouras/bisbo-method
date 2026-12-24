---
name: verify
description: How to test this project and see it running. Use it before you report any change as done, when you check somebody else's work, and whenever you need to see what a user sees.
---

# Checking <project name>

## 1. The full check, always

```
<the full check command>
```

It passes when <what the last lines say, for example "0 failed">. While you work, run only the part you need: `<test command for one
file>`. Never run two full checks at once.

## 2. The running project, for anything a user can see

1. Start it: `<run command>`. It is ready when <what you see>.
2. Go to the screen, page or command that changed.
3. Look. Is everything there, readable and in its place? Name the worst thing you see, even if every test passes.
4. Take a picture for the report.

## 3. What else, by what you changed

| Changed | Also do |
| --- | --- |
| A bug | Its test fails on the old code first, then passes |
| A web page | Look at it at phone width, with only the keyboard, on a slow connection, with the text at 200%, and with something that fails to load. Your own fast computer hides all of these. The browser's developer tools can imitate a phone, a slow connection and a failed request. |
| <Saved data or its format> | <Open old data with the new version> |
| <Something that has to stay fast> | <Measure before and after> |

## 4. Afterwards

Stop everything you started. In the report, quote the lines you saw and say what you did not check.

**Not covered by any of this:** <for example: real payments, other browsers, whether it is any good>.
