# OLDdotfiles

An archive of old Linux dotfiles and personal scripts (circa 2011-2015), from an Arch Linux
desktop running i3 (with herbstluftwm, fluxbox and subtle configs from earlier periods). Not
maintained; kept for reference. The current macOS dotfiles are managed separately with chezmoi.

Files are kept per machine in the same layout as `$HOME`. There is no install or linking script.

## Layout

| Path | Contents |
| --- | --- |
| `LAPTOP/` | Home-directory files for the laptop. |
| `WORK/` | Home-directory files for the work machine (a smaller subset of the same tools). |
| `ARCHIVE/` | Configs no longer in use: fluxbox, Xmodmap, xbindkeys, Taskwarrior/todo.txt, old tmux, a router settings backup, and Total Commander settings for Windows (`WIN/TC`). |

Inside `LAPTOP/` and `WORK/`:

- Shell and terminal: `.zshrc`, `.zshenv`, `.bashrc`, `.profile`, `.tmux.conf` / `.tmux/`,
  `.Xresources`, `.urxvt/`, `.colors/`, `.fonts/`.
- X session and window manager: `.xinitrc`, `.i3/` (i3 config, i3status, i3pystatus),
  `.screenlayout/` (xrandr layouts), `.config/sxhkd`, `.config/dunst`, `.config/i3blocks`,
  `.conkyrc`, `.config/herbstluftwm`, `.config/subtle`.
- Applications: MPD and clients (`.mpdconf`, `.ncmpcpp`, `.config/clerk`, `.config/cantata`,
  `.config/gmpc`, `.config/lyvi`), beets, ranger, Midnight Commander (`.mc`, `.config/mc`),
  Double Commander, Worker, SpaceFM, Pentadactyl/Vimperator, dwb, surfraw, rofi-pass,
  feh, Inkscape, KDE settings, gitconfig, unison, filebot, and others under `.config/`.
- `bin/` - small launcher and helper scripts (many later moved to the `zeltak/bin` repo).
- `scripts/` - personal scripts grouped by topic: audio/MPD, conky, dmenu/rofi/dzen2 menus, i3,
  mail (mutt, Gmail), org-mode, pacman, power, PulseAudio, RAID, sshfs, Taskwarrior, tmux,
  uploaders, XBMC/Kodi, utilities, and `zz_archive/` for retired scripts.
- `bookmarks`, `xbookmarks` - bookmark files; `MLT/` - icons, avatars and other image assets;
  `robot/` (WORK) - data for the `robot` bookmark tool.

## Usage

Treat this as reference material. To reuse a config, copy or symlink the individual file into
`$HOME`. Many files contain hard-coded home-directory paths and depend on Linux/X11 tools
(i3, urxvt, dmenu/rofi, xrandr), so they will not work on macOS without changes.
