# dotfiles

## Quick Start

With [chezmoi](https://github.com/twpayne/chezmoi) installed:

```
chezmoi init --apply TimoSutterer
```

On a new machine:

```
sh -c "cd $HOME && $(curl -fsLS get.chezmoi.io)" -- init --apply TimoSutterer
```

[Containerized](https://hub.docker.com/r/timosutterer/dotfiles):

```
docker run -it timosutterer/dotfiles
```

## Git Identity

The dotfiles set no Git identity. Put yours, or any other machine-local Git settings, in `~/.config/git/local/config`:

```
[user]
    name = Your Name
    email = you@example.com
```

## Usage Guide

For more detailed usage information and advanced customization options, see the [full documentation](docs/README.md).

## Troubleshooting

### Display Issues

If colors or symbols don't render correctly in your terminal, see the [Powerlevel10k troubleshooting guide](docs/p10k-troubleshooting.md) for font installation and display configuration help.

### Keyboard Shortcut Issues

If you're experiencing issues with keyboard shortcuts (e.g. Ctrl+P) in Docker containers, see the [Docker troubleshooting guide](docs/docker-troubleshooting.md) for solutions.
