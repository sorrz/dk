# dk

A small live dashboard for Docker containers in the terminal: status, CPU and
RAM per container, totals at the bottom, and single keys instead of docker
commands. One Python 3 file with no dependencies beyond the `docker` command.

![dk showing eight sample containers in the cyberpunk theme](docs/screenshot.png)

## Requirements

- Linux (developed on Kali). macOS may work but is untested; Windows needs WSL.
- Python 3.7 or newer with the standard `curses` module (tested on 3.14).
- The `docker` command, and a user that may access Docker or use sudo.
- A terminal with 256 colors for the full palettes. Fewer colors also work.

## Install

```bash
git clone https://github.com/sorrz/dk.git
cd dk
install -Dm755 dk ~/.local/bin/dk
```

Then run `dk`. This needs `~/.local/bin` on your `PATH`. If your user may not
access the Docker socket, `dk` restarts itself through sudo.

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

## License

[MIT](LICENSE)
