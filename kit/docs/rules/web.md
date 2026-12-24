# Web pages

Rules for every page that opens in a browser. They are general good practice, not taken from this project's code. The owner can
take out any line that does not fit. How to look at a page: the `verify` skill.

## Elements

- **Use the real ones.** A button for an action, a link for going somewhere, a label for every field, real headings and lists.
  They work with a keyboard and a screen reader (a program that reads the page out loud) without extra code. A clickable `div`
  does not.
- **Anything people may want to share or come back to has its own address.**
- **A picture that says something has a description** (`alt`). A picture that is only decoration has an empty one.

## Keyboard and touch

- **Never remove the focus outline,** the ring that shows where the keyboard is, without putting another visible one in its place.
- **Nothing important shows only on hover.** Phones have no hover.

## Forms

- **Check twice.** In the browser for quick feedback, and again on the server, because anyone can skip the first check.
- **Show a mistake after the user has typed,** not before. Next to the field, in words, not only in red.
- **The example text inside a field is not its label.** It disappears when somebody types.

## Text from users

- **It goes on the page as text, never as HTML.** Otherwise it can run code in somebody else's browser.

## Speed

- **Send less.** Images in the size and format they are shown in. The ones further down load when somebody gets there.
- **Keep what does not change,** so that the browser does not fetch it again.
- **A script from another company's server never holds up the page.** If their server hangs, only that one feature is missing.

## When something fails

- **Decide what shows** while the page loads, when there is nothing to show yet, and when a script, a font or a request fails. Never
  a blank page.

## Styles

- **Colours, sizes and spacing are defined once,** with a name, and used from there.
- **Text sizes grow with the user's own setting:** `rem`, not `px`.
