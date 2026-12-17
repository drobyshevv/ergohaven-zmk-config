# Ergohaven OP36 ZMK Config
[English](README.eng.md) | [Русский](README.md)

Personal [ZMK](https://zmk.dev/) firmware configuration for the **Ergohaven OP36** split keyboard.

## Keymap

The keymap uses a 36-key layout with four main layers.

### Base Layer

![Base Layer](docs/layers/base_layer.png)

### Navigation Layer

![Navigation Layer](docs/layers/nav_layer.png)

### Symbols Layer

![Symbols Layer](docs/layers/sym_layer.png)

### Adjust Layer

![Adjust Layer](docs/layers/adj_layer.png)


## Building

Firmware is built automatically using GitHub Actions.

Available build targets:
- `op36_left` — left half.
- `op36_right` — right half.
- `settings_reset` — reset keyboard settings.

## Structure

```text
.
├── build.yaml
├── config/
│   ├── op36.keymap
│   ├── op36_ruen.keymap
│   ├── op36.conf
│   ├── op36.json
│   ├── keys_ru.h
│   └── west.yml
└── docs/
    └── layers/
```

Based on [ZMK Firmware](https://github.com/zmkfirmware/zmk).