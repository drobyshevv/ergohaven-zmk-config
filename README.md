# Ergohaven OP36 ZMK Config
[English](README.eng.md) | [Русский](README.md)

Персональная конфигурация прошивки [ZMK](https://zmk.dev/) для разделённой клавиатуры **Ergohaven OP36**.

## Раскладка

Используется 36-клавишная раскладка с четырьмя основными слоями.

### Base — основной слой

![Base Layer](docs/layers/base_layer.png)

### Nav — навигация и цифры

![Navigation Layer](docs/layers/nav_layer.png)

### Sym — символы

![Symbols Layer](docs/layers/sym_layer.png)

### Adjust — дополнительные функции

![Adjust Layer](docs/layers/adj_layer.png)

## Сборка

Прошивки автоматически собираются через GitHub Actions.

Доступные конфигурации:
- `op36_left` — левая половина.
- `op36_right` — правая половина.
- `settings_reset` — сброс настроек клавиатуры.

## Структура проекта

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

Основано на [ZMK Firmware](https://github.com/zmkfirmware/zmk).