# lobby

The room every new terminal tab opens in.

![lobby](docs/screenshot.png)

Open a tab and lobby greets you. Press enter, or just wait five seconds, and you get your usual shell.
Or pick a project and land in its folder with [Claude Code](https://claude.com/claude-code) already running.

- **Launchers** on top: shell, claude, anything you put in the config. The first one starts by itself.
- **Your projects as a tree**: one section per projects folder, `_groups` inside them fold away.
- **New project**: pick where it goes, type a name, the folder is created and claude starts inside it.
- **Details** beside the tree: git branch and changes, Claude sessions already open in that folder.
- **Search** by scattered letters: `/` then `lwl` finds `led_wall`.
- **Touch screens**: a phone or tablet on Tailscale, or listed in `[devices]`, gets rows three lines high, opens
  with a tap, scrolls with a drag, and has a title bar three rows high with `‹ back` on the pages below the
  list and a `⋯` button for the command list. Each project ends with its own `⋯`: resume, shell, Finder, its window.
  A tap opens only when the finger stays put, so a drag never starts anything.
- **Command list**: `?` (or `⋯` on a touch screen) lists every action of the screen with its key.
- **A chair** turns at the bottom left of the details panel, drawn live in 3D in your theme's colour.
  `animation` in the setup: 3D, still, braille dots (turning or still), or none.
- One file, Python 3 standard library only. Any error drops you into the shell, so a tab is never stuck.

## Install

With [Homebrew](https://brew.sh):

```sh
brew install stosumarte/tap/lobby
```

Or as a single file:

```sh
mkdir -p ~/.local/bin
curl -fsSL https://github.com/stosumarte/lobby/releases/latest/download/lobby -o ~/.local/bin/lobby
chmod +x ~/.local/bin/lobby
```

Try it by hand with `~/.local/bin/lobby` (Homebrew: `lobby`). Then pick one of the two ways below to get it in every new tab.
The lines below use `~/.local/bin/lobby`: with Homebrew, put the path `which lobby` prints in its place.

### Without tmux

Put this line at the very top of `~/.zshrc` (bash: `~/.bashrc`), above anything that prints
or asks for input, such as Powerlevel10k's instant prompt:

```sh
[[ -z $LOBBY && $- == *i* && -t 0 ]] && exec ~/.local/bin/lobby --auto
```

Every new interactive shell turns into lobby. The shell lobby opens for you carries `LOBBY=1`,
so the line runs once per tab and never loops; shells you start from there skip it too.
It works in any terminal app, and also in SSH logins: add your own conditions to the line if you
don't want it there.

### With tmux

Make lobby tmux's default command, in `~/.tmux.conf`:

```tmux
set -g default-command "$HOME/.local/bin/lobby --auto"
```

then `tmux source-file ~/.tmux.conf`. It applies to new windows and new panes. With iTerm2's tmux
integration (`tmux -CC`) every new tab is a tmux window, so it opens on lobby too.
Only with tmux, `g` jumps to a Claude session already open in another window.

`--auto` tells lobby it was opened by a new tab. To stop it opening by itself without touching these
lines, set `autostart = no` in the config: new tabs get your plain shell, and `lobby` still opens it by hand.

Needs Python 3: on macOS `/usr/bin/python3` comes with the Command Line Tools (`xcode-select --install`).
Built and used on macOS; Linux should work but is untested.

To update, run the `curl` line again. `lobby --version` tells which one you have;
[releases](https://github.com/stosumarte/lobby/releases) lists what changed.

## Keys

| key | does |
| --- | --- |
| `↑` `↓` | move (also `ctrl-p` `ctrl-n`, page up/down, mouse wheel) |
| `←` `→` | fold and unfold a section or group |
| `enter` | start the launcher, open claude in the project, fold a section |
| `i` | open claude with `/inizio <project>`, whatever `enter` does (projects the Arturo plugin knows) |
| `s` | shell in the project folder |
| `r` | resume one of the project's past Claude conversations |
| `g` | jump to the Claude session already open in that project (tmux) |
| `o` | reveal the folder in Finder |
| `/` | search; `esc` clears it |
| `esc` `q` | start the first launcher (your shell) |
| `c` | open the setup screen: language, theme, timer, order, how project sessions start, project folders |
| `u` | update lobby, when the title bar shows a new version: `brew upgrade`, `git pull` or a fresh download, depending on how it was installed |

Any key stops the countdown.

## Config

The first time lobby opens, with no config yet, it asks which folders hold your projects.
Its first row picks the language, English or Italian: only the labels change, the keys stay the same.
The second picks the colour theme (claude, ember, ocean, forest, violet, mono, dusk), shown as you switch.
The third sets the timer of the first launcher: never, or 3 to 30 seconds.
The fourth orders the projects: A to Z, or recent first (the newest of Arturo's last handoff,
the folder's last change and the last git change).
With the Arturo plugin installed, a fifth row picks how a project session starts: with `/inizio <project>`, or empty.
`enter` on these rows opens their list (`←→` steps through it), `enter` or `space` ticks a folder,
`s` saves after a yes, and `esc` leaves, asking first only if something changed. The mouse works too.
Every folder you tick becomes a category in the tree, named after the folder: tick `~/Projects`
for one category, or the folders inside it for one category each. The number in a ticked box is the
category's place in the tree: a folder you tick goes last, so untick and tick again to move it down
(or write the order in `roots`). Or press `a`: Claude Code starts
in the tab, looks at your folders (and your projects, when the Arturo plugin is installed), proposes a
config and writes it once you agree. `esc` asks again next time;
`c` in lobby, or `lobby --setup`, opens the same screen whenever you want to change it.

Optional: `~/.config/lobby/config.ini`. Every key has a default; `lobby --print-config` prints them all.

```ini
[lobby]
# open by itself in new tabs (lines with --auto); no = plain shell, `lobby` by hand still works
autostart = yes
# seconds before the first launcher starts; 0 waits forever
timeout = 5
# colours: claude, ember, ocean, forest, violet, mono or dusk (256-colour terminals)
theme = claude
# xterm-256 colour of the title bar and the highlight; empty = the theme's
accent =
# once a day, ask GitHub for the newest release and show it in the title bar
check_updates = yes
# what you read: en, it, or auto (from $LANG); keys are the same in every language
language = auto
# the chair in the details panel: 3d (turning), static, braille, braille_static or off
animation = 3d

[projects]
# folders shown as sections, comma separated, ~ and globs allowed
roots = ~/Projects/work, ~/Projects/own
# subfolders starting with this are groups of projects
group_prefix = _
# order of the projects: name (A to Z) or recent (worked on last at the top)
sort = name
open = claude
resume = claude --resume
# new project names: lowercase, spaces and dashes become underscores
snake_case_names = yes

[launchers]
# top to bottom: label = command (empty = plain shell); replaces the default list
shell =
claude = claude
btop = btop

[devices]
# only for what Tailscale can't tell: name = address, touch or keyboard
phone = 192.168.1.20, touch
```

iPhones, iPads and Androids that connect over Tailscale are touch by themselves; a line in `[devices]` wins.
The address there is the first field of `SSH_CONNECTION`; inside tmux lobby asks for the
client in use, so one session shared by a laptop and a phone shows each its own mode.

How the tree is read: every folder in `roots` is a section, and each of its subfolders is a project.
A subfolder whose name starts with `_` is a group, and the folders inside it are projects.
Sections follow the order of `roots`; inside a section the groups come first, then the projects.

`lobby --check` prints the tree it would show and runs its self-checks, without a terminal.

## Arturo

If the Arturo plugin for Claude Code is installed, lobby also shows each project's last handoff,
open and overdue todos and where it stands, and opens known projects with `/inizio <project>`.
Turn it off with `enabled = off` in an `[arturo]` section; `inizio = no` keeps the rest and opens projects
in an empty Claude session: `i` still starts one with `/inizio <project>`.

## Releasing

Bump `__version__` at the top of `lobby` and push to main. CI runs `lobby --check` and publishes
the release, with the commits since the last one as notes. Pushes that keep the version publish nothing.

## License

GNU GPL v3 ([LICENSE](LICENSE)): use it, change it, share it; shared changes stay open under the same license.
