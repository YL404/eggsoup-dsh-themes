# Eggsoup DSH Themes

GitHub: [YL404/eggsoup-dsh-themes](https://github.com/YL404/eggsoup-dsh-themes)

One theme manager plugin for the DSH web UI. It carries fifteen static dark themes and adds a **Themes** page to the **Settings** navigation:

- Vitesse Nyx
- Vitesse Nyx Emerald
- Catppuccin Mocha Nyx
- Lilac Soft Nyx
- Visual Studio Dark Nyx
- Neutral Slate Nyx
- Inkstone Xuanmo Nyx
- Inkstone Canghai Nyx
- Misty Teal Nyx
- Aurora Nyx
- Verdant Soft Nyx
- Fields of the Shire Nyx
- Gruvbox Nyx
- Flexoki Dark Nyx
- Redshift Nyx

Selecting a theme installs one `--dsw-*` token-override layer over the active DSH appearance, so the built-in Appearance setting stays authoritative. A small model-picker skin rides along: the selected model row takes the theme's accent gradient, and the effort pane becomes a segmented control with a sliding indicator. It reads theme tokens only and relies on the menu's internal `data-menu-material` / `data-menu-group` hooks plus its `menuitemradio` rows, so a future DSH menu refactor can drop the skin without affecting the rest of the theme. The Nyx themes are dark-only. The plugin swaps the selected theme's surface stylesheet and stores the selection in browser `localStorage`. Choosing **Reset to default** removes the override layer. Each theme card shows a miniature interface built from the theme's own palette and reuses its real pixel-art backdrop.

The plugin does not import external theme files. The T3 Nyx themes are declared as compact specs in `NYX_SPECS` and expanded via `buildNyxTokens` / `buildNyxCss` in `client.js`.

## Requirements

- DeepSeek Harness `>=0.2.1-rc.5 <0.3.0` (declared in `engines.dsh`)
- The Web GUI: the client half targets `platform: web`

## Install

CLI:

```sh
dsh plugin --profile desktop add eggsoup-dsh-themes
```

GUI: **Plugins → Install**, enter `eggsoup-dsh-themes`, confirm, then reload or restart if the plugin row does not appear.

Uninstall with `dsh plugin --profile desktop remove eggsoup-dsh-themes`, or remove the bundle from **Plugins**.

## Where state lives

The selected theme id is stored in browser `localStorage` under `eggsoup-dsh-themes:selected`. The plugin makes no network requests and sends no telemetry.

## License

MIT

