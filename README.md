# IoskeleyMono Nerd Font

[IoskeleyMono](https://github.com/ahatem/IoskeleyMono) patched with [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts) glyphs.

IoskeleyMono is a custom configuration of [Iosevka](https://github.com/be5invis/Iosevka) designed to mimic the look and feel of Berkeley Mono, created by [Ahmed Hatem](https://github.com/ahatem).

This repo provides IoskeleyMono patched with Nerd Fonts icons for use in terminals, editors, and other developer tools.

## Variants

| Variant | Description |
|---------|-------------|
| **IoskeleyMono Nerd Font** | Standard patched version with all Nerd Font glyphs |
| **IoskeleyMono Nerd Font Mono** | Monospace-strict variant (all glyphs forced to single-cell width) |

Each variant includes 12 font files: Regular, Italic, Light, Light Italic, Medium, Medium Italic, SemiBold, SemiBold Italic, Bold, Bold Italic, ExtraBold, ExtraBold Italic.

## Installation

### Arch Linux / manual install

```bash
mkdir -p ~/.local/share/fonts/ioskeley
cp ttf/*.ttf ~/.local/share/fonts/ioskeley/
fc-cache -fv
```

### Note for kitty users

Kitty requires a full restart (not just config reload) to pick up newly installed fonts.

## How this was built

1. Downloaded TTF files from [IoskeleyMono releases](https://github.com/ahatem/IoskeleyMono/releases)
2. Patched with [Nerd Fonts font-patcher](https://github.com/ryanoasis/nerd-fonts#font-patcher) using `--complete` (and `--complete --mono` for the Mono variant)
3. Restored original vertical metrics (ascender/descender/line gap) that the patcher overrides

## Credits

- **IoskeleyMono** by [Ahmed Hatem](https://github.com/ahatem) - [IoskeleyMono](https://github.com/ahatem/IoskeleyMono)
- **Iosevka** by [Belleve Invis](https://github.com/be5invis) - [Iosevka](https://github.com/be5invis/Iosevka)
- **Nerd Fonts** by [Ryan L McIntyre](https://github.com/ryanoasis) - [nerd-fonts](https://github.com/ryanoasis/nerd-fonts)

## License

SIL Open Font License, Version 1.1 - see [LICENSE](LICENSE).
