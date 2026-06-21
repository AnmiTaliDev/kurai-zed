# kurai — Zed theme

A Zed theme based on the kurai palette.

---

## Installation

1. Open Zed
2. Go to `~/.config/zed/themes/` (create the folder if it does not exist)
3. Copy `kurai.json` there:

```bash
mkdir -p ~/.config/zed/themes
cp kurai.json ~/.config/zed/themes/
```

4. Open Zed settings (`cmd+,` / `ctrl+,`) and set:

```json
{
  "theme": "Kurai"
}
```

Or switch via the command palette: `theme selector: toggle`

---

## What it covers

- Editor (background, gutter, active line, wrap guide, highlights)
- Syntax (all built-in Zed token types)
- Terminal (16 ANSI colors)
- UI (tabs, toolbar, status bar, title bar, panels, borders)
- Scrollbar
- Git decorations (created, modified, deleted, conflict, renamed)
- Diagnostics (error, warning, info, hint)
- Multi-cursor players (8 colors)

---

## License

CC BY-SA 4.0
