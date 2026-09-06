# Catthode for Starship

> **From CRT to OLED.** Bringing warmth back to a world of cold themes. [cattho.de](https://cattho.de/)

A Catthode palette plus a ready-to-use, glyph-safe prompt preset for [Starship](https://starship.rs/).

![Catthode Starship preview](preview/catthode-starship.svg)

## Use the complete preset

Copy [`starship.toml`](starship.toml) to `~/.config/starship.toml`, or test it without replacing your configuration:

```sh
STARSHIP_CONFIG=/path/to/catthode/starship.toml starship prompt
```

## Use only the palette

Copy [`themes/catthode.toml`](themes/catthode.toml) into your existing Starship configuration, then add this near the top:

```toml
palette = "catthode"
```

Palette tables must be defined after the `palette` setting. Starship has no theme store, so GitHub releases are the distribution path.

## Validation

CI parses both TOML files, checks them against Starship's current schema, downloads Starship only on the disposable runner, and renders Bash, Zsh, Fish, and PowerShell prompt output.

## License

MIT
