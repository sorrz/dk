# dk

A small live dashboard for Docker containers in the terminal: status, CPU and
RAM per container, totals at the bottom, and single keys instead of docker
commands. One Python 3 file with no dependencies beyond the `docker` command.

## Install

```bash
install -Dm755 dk ~/.local/bin/dk
```

Then run `dk`. If your user may not access the Docker socket, it restarts
itself through sudo.

## Keys

| Key | Action |
|---|---|
| Up/Down or `w` `s` | Move |
| Left/Right or `a` `d` | Change sort column |
| Space | Start / stop (resumes a paused container) |
| `r` | Restart |
| `l` or Enter | Follow logs (Ctrl-C returns) |
| `e` | Shell in the container (`exit` returns) |
| `x` | Remove a stopped container (asks first) |
| `h` | Hide / show stopped containers |
| `/` | Filter by name or image (Esc clears) |
| `t` | Next theme |
| `q` | Quit |

Space and `r` act immediately, without asking.

## Themes

- `cyberpunk` (default): black, yellow, cyan and red
- `dark` and `light`: calmer palettes
- `system`: dark or light, following the desktop setting when `dk` starts

Press `t` to switch. The choice is saved in `~/.config/dk/theme` when you quit.
`dk --theme light` uses a theme for one run only.
