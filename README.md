# ghostty pimp-module

[PimpMyRice](https://github.com/daddodev/pimpmyrice) module for [Ghostty](https://ghostty.org).

## Set up

```bash
pimp module install ghostty
```

On every theme apply the module writes `pimp` to `$XDG_CONFIG_HOME/ghostty`, which defaults to `~/.config/ghostty`, then sends running Ghostty instances SIGUSR2 so they reload. Ghostty handles SIGUSR2 since 1.2; older versions quit on it, so update Ghostty first. The file sets the palette, the font, the opacity and the padding. It runs on Linux only.

Remove the colors and font from your Ghostty config, then add this line to it:

```
config-file = ?pimp
```
