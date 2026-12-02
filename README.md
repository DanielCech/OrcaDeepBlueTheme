# Deep Blue for Orca

A dark app theme for [Orca](https://github.com/stablyai/orca). It keeps the deep blue colors and syntax highlighting of [Night Owl](https://github.com/sdras/night-owl-vscode-theme) and makes the chrome around them quieter.

## What changes compared to Night Owl

- **Soft separators.** Borders and dividers are low-contrast navy (`#122d42`) instead of bright grey-blue (`#5f7e97`). Inputs and popovers keep a slightly stronger outline so they stay readable.
- **Cleaner tabs.** The tab strip is a shade darker than the window, the active tab has the editor's background so it joins the content below it, and a thin teal line (`#7fdbca`) marks it. Inactive tab labels are dimmed.
- **Visible hover and selection.** Hovered and selected rows, including the current workspace in the left sidebar, get a subtle `#0b2942` fill (Night Owl uses the background color, so they don't show).

Everything else, including the background `#011627`, text colors, primary purple and the full syntax token palette, comes from Night Owl.

## Install

```sh
orca plugin install DanielCech/OrcaDeepBlueTheme
```

Then choose **Deep Blue** in Orca's Settings → Appearance. It's a content-only plugin: nothing runs, so it needs no approval.

## Develop

```sh
git clone https://github.com/DanielCech/OrcaDeepBlueTheme
cd OrcaDeepBlueTheme
orca plugin validate .
orca plugin dev load .     # loads this folder into Orca; it reloads when files change
```

Edit `themes/deep-blue.json`. Orca caps a theme file at 16 KB, so it's stored compact. The tokens you can set are listed in [plugin-theme-tokens.md](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-theme-tokens.md).

## License

MIT. Colors and syntax highlighting are based on Night Owl by Sarah Drasner (MIT).
