# Claude Code Statusline Setup (ccstatusline)

Portables Setup fuer eine icon-basierte, pfeillose Statusline in Claude Code — zeigt
Model, Context-Fuellstand, Kosten, Cache-Effizienz, Session- & Block-Timer und Git.

Getestet auf: macOS, iTerm2, zsh, Node 24, ccstatusline 2.2.x.

Beispiel (mit gerenderter Nerd Font):

```
[*] Opus 4.8 | [gauge] [##....] 45k/200k (22%) | git main +10/-2
[$] $0.42 | [bolt] 94% | [clock] 1h 20m | [hourglass] 2h 40m
```

> Die `[*]`, `[gauge]` usw. sind Nerd-Font-Icons (siehe Tabelle unten). In der Config
> stehen sie als transport-sichere `\uXXXX`-Escapes — funktioniert per Copy-Paste ueberall.

---

## Voraussetzungen

1. **Node.js** (v18+). Check: `node --version`. Falls nicht da: `brew install node`.
2. **Eine Nerd Font** (fuer Icons). Empfehlung MesloLGS:
   ```bash
   brew install --cask font-meslo-lg-nerd-font
   ```
3. **Terminal auf die Nerd Font stellen** (sonst erscheinen Icons als Kaestchen):
   - **iTerm2:** `Cmd+,` -> Profiles -> Text -> Font -> **MesloLGS Nerd Font** (Groesse z. B. 14)
   - **VS Code Terminal:** Setting `terminal.integrated.fontFamily` -> `"MesloLGS Nerd Font"`
   - **Terminal.app:** Settings -> Profiles -> Text -> Font aendern

> Schriftgroesse ist eine **Terminal**-Einstellung, nicht Claude Code.
> In iTerm2 live: `Cmd +` / `Cmd -` / `Cmd 0`.

---

## Schritt 1 — Statusline in Claude Code aktivieren

Ergaenze in `~/.claude/settings.json` den `statusLine`-Block (bestehende Keys behalten!):

```json
{
  "statusLine": {
    "type": "command",
    "command": "npx -y ccstatusline@latest",
    "padding": 0
  }
}
```

Erster Aufruf laedt das Paket per `npx` (einmalig ein paar Sekunden), danach gecached.

---

## Schritt 2 — ccstatusline-Config ablegen

Datei anlegen unter `~/.config/ccstatusline/settings.json` mit exakt diesem Inhalt.
Die `\uXXXX`-Escapes sind reines ASCII und werden von ccstatusline zu den Icons geparst:

```json
{
  "version": 3,
  "lines": [
    [
      { "id": "1", "type": "custom-text", "color": "cyan", "customText": "\uf069 " },
      { "id": "2", "type": "model", "color": "cyan", "rawValue": true },
      { "id": "3", "type": "separator" },
      { "id": "4", "type": "custom-text", "color": "green", "customText": "\uf0e4 " },
      { "id": "5", "type": "context-bar", "color": "green", "rawValue": true },
      { "id": "6", "type": "separator" },
      { "id": "7", "type": "git-branch", "color": "magenta", "rawValue": true, "icon": true },
      { "id": "8", "type": "git-changes", "color": "yellow", "rawValue": true }
    ],
    [
      { "id": "9", "type": "custom-text", "color": "yellow", "customText": "\uf155 " },
      { "id": "10", "type": "session-cost", "color": "yellow", "rawValue": true },
      { "id": "11", "type": "separator" },
      { "id": "12", "type": "custom-text", "color": "green", "customText": "\uf0e7 " },
      { "id": "13", "type": "cache-hit-rate", "color": "green", "rawValue": true },
      { "id": "14", "type": "separator" },
      { "id": "15", "type": "custom-text", "color": "blue", "customText": "\uf017 " },
      { "id": "16", "type": "session-clock", "color": "blue", "rawValue": true },
      { "id": "17", "type": "separator" },
      { "id": "18", "type": "custom-text", "color": "magenta", "customText": "\uf252 " },
      { "id": "19", "type": "block-timer", "color": "magenta", "rawValue": true }
    ],
    []
  ],
  "flexMode": "full-minus-40",
  "compactThreshold": 60,
  "colorLevel": 2,
  "inheritSeparatorColors": false,
  "globalBold": false,
  "gitCacheTtlSeconds": 5,
  "minimalistMode": false,
  "powerline": {
    "enabled": false,
    "separators": [""],
    "separatorInvertBackground": [false],
    "startCaps": [],
    "endCaps": [],
    "autoAlign": false,
    "continueThemeAcrossLines": false
  }
}
```

---

## Schritt 3 — Testen (ohne CC-Neustart)

```bash
printf '%s' '{"hook_event_name":"Status","session_id":"t","model":{"id":"claude-opus-4-8","display_name":"Opus 4.8"},"workspace":{"current_dir":"'"$HOME"'","project_dir":"'"$HOME"'"},"cost":{"total_cost_usd":0.42,"total_duration_ms":1920000,"total_lines_added":10,"total_lines_removed":2},"transcript_path":"/dev/null"}' | npx -y ccstatusline@latest
```

Sichtbar wird die Leiste in einer **neuen Claude-Code-Session** (unten).

---

## Was die Leiste zeigt

| Codepoint | Icon-Idee | Widget | Bedeutung |
|-----------|-----------|--------|-----------|
| `\uf069` | Asterisk (~ Anthropic-Mark) | `model` | Aktives Modell |
| `\uf0e4` | Gauge | `context-bar` | Context-Fuellstand (Tokens + % bis Auto-Compact) |
| `\u2387` | Branch | `git-branch` + `git-changes` | Branch & geaenderte Zeilen (eingebautes Icon via `"icon": true`) |
| `\uf155` | Dollar | `session-cost` | Kosten der Session in $ |
| `\uf0e7` | Bolt | `cache-hit-rate` | Anteil Input-Tokens aus dem Prompt-Cache. Hoch (~90%+) = guenstig (Cache-Reads ~10% vs. normalem Input). Sackt der Wert ab, wird Kontext teuer neu berechnet. |
| `\uf017` | Clock | `session-clock` | Laufzeit der Session |
| `\uf252` | Hourglass | `block-timer` | Restzeit im 5-Stunden-Nutzungsblock des Abos |

---

## Anpassen

- **Interaktiver Konfigurator** (Live-Vorschau, Farben, Widgets, Powerline-Themes):
  ```bash
  npx ccstatusline@latest
  ```
- **Model-Icon tauschen** — `customText` von id `1` aendern. Alternativen (als Escape):
  `\uf544` Robot · `\uf0d0` Magic-Wand · `\uf069` Asterisk (aktuell)
- **Weitere Widget-Typen:** `context-percentage`, `tokens-total`, `tokens-input`/`-output`/`-cached`,
  `output-speed`, `weekly-usage`, `weekly-opus-usage`, `compaction-counter`, `current-working-dir`, `git-sha`.
- **Dicke Powerline-Pfeile aktivieren** (falls doch gewuenscht): `powerline.enabled` -> `true`,
  `separators` -> `["\ue0b0"]` (braucht Nerd Font).

---

## Portieren — das ist alles

| Datei | Zweck |
|-------|-------|
| `~/.claude/settings.json` | aktiviert die Statusline (`statusLine`-Block) |
| `~/.config/ccstatusline/settings.json` | Aussehen & Widgets |

Plus: Nerd Font installiert **und im Terminal ausgewaehlt**.
