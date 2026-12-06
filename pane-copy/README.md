# Pane Copy

Copy a terminal's address from its pane header or the command palette, then share it with another agent so it can run `hc read <id>`.

Hover a terminal pane's header and click **Copy terminal ID** just left of Split, or run **Copy Terminal ID** from the command palette to copy the focused terminal's address. The clipboard gets an address such as `t2`, and the toast says “Copied Herdr terminal t2 (hc read t2)” for two seconds.

Pane Copy replaces a layout's pane header and keeps its Split, Zoom, and Close controls. A pane that hosts another mod instead of a terminal has no terminal address to copy.

## Install

1. Download or clone this repository. Copy [`mods/pane-copy/`](mods/pane-copy/) into the `mods/` directory in your Herdr app home. The default is `~/.config/herdr-app`. Use your `HERDR_APP_HOME` if you set one.
2. In the Herdr command palette, use **Duplicate layout** to make a personal copy of your layout. For the default Herdr layout, you can also run `herdr-app do layout.clone '{"name":"main","as":"main-pane-copy"}'`.
3. Open the personal layout's JSON file under `layouts/` in the same Herdr app home. In each tab block's `content.pane`, set `lone` to `true` and change `header.content.mod` to `"pane-copy"`. Keep the header's existing height, position, and other settings. If the tab block has no pane frame, add a `pane` entry alongside `tab` in `content` with this value:

   ```json
   {
     "lone": true,
     "header": {
       "content": { "mod": "pane-copy" },
       "height": 32,
       "position": "top",
       "reveal": "always"
     }
   }
   ```

Herdr reloads the personal layout when you save. The header applies to each terminal split and to tabs with a single terminal. To remove the mod, switch back to your original layout or restore the original header reference before removing `mods/pane-copy/`.

## Source

Adapted from Herdr's shipped [`sheet-pane` header and pane artwork](https://github.com/herdrdev/herdr-app/tree/5878172/defaults/mods), licensed under Apache 2.0. This adaptation adds the terminal-address copy control using Herdr's native mod clipboard API.
