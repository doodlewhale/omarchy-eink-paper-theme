# Eink Paper

A cool grey light theme for Omarchy. It is meant to feel like reading a Kindle: the desktop stays grey, and red, green, yellow, and blue are printed spot colours for errors, additions, warnings, and the accent.

![Eink Paper preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/doodlewhale/omarchy-eink-paper-theme
```

Or open Super + Space, then Install → Style → Theme, and paste that URL.

## Optional

A theme installed from a git repo drops Lua and terminal configs. These snippets stay outside the theme.

To turn animations off and set the window border to 3, add this to your Hyprland config:

```lua
hl.config({
  animations = {
    enabled = false,
  },
  general = {
    border_size = 3,
  },
})
```

To turn Foot blur off, copy this to `~/.config/omarchy/themed/foot.ini.tpl`:

```ini
[colors-dark]
foreground={{ foreground_strip }}
background={{ background_strip }}
blur=no
selection-foreground={{ selection_foreground_strip }}
selection-background={{ selection_background_strip }}

cursor={{ background_strip }} {{ bright_foreground_strip }}

regular0={{ background_strip }}
regular1={{ red_strip }}
regular2={{ green_strip }}
regular3={{ yellow_strip }}
regular4={{ blue_strip }}
regular5={{ purple_strip }}
regular6={{ cyan_strip }}
regular7={{ foreground_strip }}

bright0={{ muted_strip }}
bright1={{ bright_red_strip }}
bright2={{ bright_green_strip }}
bright3={{ bright_yellow_strip }}
bright4={{ bright_blue_strip }}
bright5={{ bright_magenta_strip }}
bright6={{ bright_cyan_strip }}
bright7={{ bright_foreground_strip }}
```

## Contrast

Body text is 10.87:1. Muted text is 4.63:1. Spot colours used as text stay at or above 4.5:1: red 10.15:1, green 5.83:1, yellow 4.63:1, accent 6.97:1.
