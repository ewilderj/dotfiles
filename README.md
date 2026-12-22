# @ewilderj dotfiles

Personal shell and terminal configuration.

## What's here

- **zsh/zshrc** — main zsh config (history, completion, editor, aliases)
- **zsh/ghostty-colors.zsh** — auto-tints Ghostty tabs (zsh version)
- **bash/bashrc** — main bash config (git prompt, editor, aliases)
- **bash/ghostty-colors.bash** — auto-tints Ghostty tabs (bash version)
- **ghostty/config** — Ghostty terminal config (Dracula theme, FiraCode Nerd Font)
- **uv/uv.toml** — hardened supply-chain defaults for `uv` (`exclude-newer`, `no-build`, `first-index`, `system-certs`, `malware-check`)

## Install

```bash
cd ~/git/dotfiles
bash install.sh
```

This symlinks configs into place (backs up any existing files to `*.bak`).
Put machine-specific config in `~/.zshrc-local` (not tracked).

## Tab coloring

Tabs are automatically colored when you work in Ghostty:

- **`~/git/<project>`** — cool-toned tints (blue, teal, green, purple…),
  tab title shows `📁 project-name`
- **SSH sessions** — warm-toned tints (red, amber, copper…),
  tab title shows `🖥 hostname`
- **Elsewhere** — default Dracula background

Colors are deterministic — the same project/host always gets the same color.
