# Pane Copy

Copy a terminal's address from its pane header or the command palette, then share it with another agent so it can run `hc read <id>`.

![Pane Copy](preview.png)

## What you see

The default Herdr layout uses a 32 px pane header. This replacement draws a row with 14 px horizontal padding and 8 px gaps. The left has a 14 px program icon and the pane name in 12.5 px text. The folder and optional branch fill the middle and truncate as the pane narrows. The theme sets the colors. When the header opts into the terminal program's background and one is available, the text uses a contrasting light or dark color.

Hovering reveals 14 px icons with 3 px padding. From left to right they are Copy terminal ID, Split right, Split down, Zoom or Unzoom, and Close. The copy button has a tooltip.

## How it behaves

Clicking the header focuses the pane. Hovering shows the controls without resizing the terminal. The copy button uses the address of the pane you click and leaves focus where it was. The **Copy Terminal ID** palette action uses the focused pane. No shortcut is assigned. The clipboard gets the address alone, such as `t2` or `vps/t2`. A two-second toast reads “Copied Herdr terminal t2 (hc read t2)” for `t2`.

A working agent shows a spinner, a blocked agent shows a “Needs you” label, and a done agent shows a dot. An idle pane has no status mark. A zoomed pane shows a clickable “Zoomed · N panes” badge that restores the other panes.

## Built from

One mod at `mods/pane-copy/`, with `main.js`, `mod.json`, and SVGs for hover controls and the spinner. It adapts Herdr's Apache 2.0 `sheet-pane` header and uses `View`, `div`, `svg`, `image`, and `h_flex`.

In a personal layout, use `pane-copy` as `content.pane.header.content.mod` on each applicable tab block. Enable `pane.lone` to show the header on single-pane tabs. There is one mod view per pane. The view looks up `props().pane` in `panes()` and uses `theme()` and `home()` for presentation. Split, focus, zoom, and close call Herdr's pane commands with that view's pane ID. For copying it uses the callback's `cx.write_to_clipboard(text)` and Herdr's `notify()`. It runs no programs.

The `mod.json` palette entry calls `pane-copy.copy-terminal-id`. Each view listens through `nextCommand()` in a `cx.spawn` task. Only the view matching `focused().pane` handles the command, and only if there is a terminal address.

## Watch out

Herdr delivers a mod command to every visible copy. Check which pane is focused before copying in the command listener to avoid duplicate toasts. The header click targets its own pane even while another pane has the keyboard. Mod panes have no terminal address, so they omit the button and do nothing on the palette command.

The mod must be active in the layout for its command listener to work. A copied folder alone does not change a shipped layout.

## Done when

- With two terminal panes visible, the header button copies the clicked pane's address, even when the other pane has focus.
- With two terminal panes visible, the palette action copies the focused pane's address and shows one toast.
- A mod pane has no copy button and leaves the clipboard alone when focused.
- Split, Zoom, Close, and hover work as in the stock header.
