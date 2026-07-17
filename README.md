# ki-os-vault-example

> Ein **fiktiver Beispiel-Vault** für ein „KI-OS" — ein persönliches Wissens- und
> Selbstorganisations-System, das mit [Claude Code](https://claude.com/claude-code)
> betrieben wird. Rein synthetische Daten (Persona „Robin Muster"), gefahrlos zum Anschauen.
>
> _An example knowledge vault for a Claude-Code-driven personal operating system. Fictional data only._

## Was das ist

Ein „KI-OS" hat **zwei getrennte Hälften**:

| Hälfte | Was | Dieses Repo |
|---|---|---|
| **Vault** | Wissen + Daten (Kontext, Prioritäten, Loops, Tages-Logs, Projekte) — ein Obsidian-Vault | ✅ **das hier** |
| **Workspace / Engine** | die Commands + Skripte, die den Vault bedienen (`/start`, `/capture`, …) | ❌ getrennt, nicht enthalten |

Dieses Repo ist der **Vault**. Es zeigt die **Struktur** und das Zusammenspiel der
Dateien an einem durchgängig erfundenen Beispiel — nützlich für Screenshots, als
Referenz und um die Idee zu verstehen.

> [!important]
> Dies ist **kein** Start-Kit zum Loslegen: Ohne die (separate) Engine passiert hier
> nichts Automatisches. Der Vault ist die Datenseite; die Commands leben woanders.
> Ein eigenständiger „Nukleus" zum Aufsetzen eines eigenen KI-OS (Workspace **und**
> Vault) ist ein separates Vorhaben.

## Struktur

```
00-inbox/         Quick Capture — schnelle, unsortierte Notizen
01-context/       Wer bin ich, mein Kontext
03-strategy/      current-priorities.md, open-loops.md
04-projects/      ein Ordner je Projekt (README + Material)
05-daily/         Tages-Logs (append-only), YYYY-MM-DD.md
09-reference/     Archiv, monthly-log.md
CLAUDE.md         Vault-Navigation + Konventionen
```

Die Persona **Robin Muster** ist freiberuflicher Entwickler & Maker mit vier
parallelen Fäden (ESP32-Hochbeet-Bewässerung, ein SaaS-Nebenprojekt, Italienisch,
Holzwerken) — konkret genug, um das System in Aktion zu zeigen, komplett fiktiv.

## Konventionen

- **Sprache:** Deutsch (technische Begriffe dürfen englisch bleiben).
- **Wiki-Links:** `[[dateiname]]` für Verweise zwischen Vault-Dateien.
- **Dateinamen:** kebab-case, keine Umlaute, keine Emojis.
- **Timestamps:** `> Letzte Aktualisierung: YYYY-MM-DD` nach Updates.

## Lizenz

[MIT](LICENSE) © 2026 Henning Halfpap — die Inhalte sind frei erfundene Beispieldaten.
