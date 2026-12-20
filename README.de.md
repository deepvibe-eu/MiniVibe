> Machine-translated from [README.md](README.md) into Deutsch — corrections welcome.

# MiniVibe

<div align="center">
  <img src="packages/desktop/build/README-images/MiniVibe.png" alt="MiniVibe screenshot" width="auto" />
</div>

<p align="center">
  <a href="https://deepvibe.eu/minivibe">minivibe.eu</a>
</p>

MiniVibe ist der **MiniMax-Build** der *Vibe*-Familie — eine unabhängige, lokal-first App, die auf der Open-Source-Engine ZCode (Apache-2.0) basiert und sich auf einen einzigen Anbieter konzentriert: **MiniMax**. Sie begann als Fork von ZCode und hat sich seitdem zu einem eigenen fokussierten Arbeitsbereich entwickelt: ein Modell, ein Arbeitsbereich, ein Partner — kein Agent.

Die *Vibe*-Familie liefert eine fokussierte App pro Anbieter — DeepVibe (DeepSeek), KimiVibe (Kimi), LamaVibe (Ollama), KlausVibe (Claude), MiniVibe (MiniMax) und TwinVibe (Gemini) — jede mit eigener Persona, eigenem Datenverzeichnis, eigener Sitzungsdatenbank und eigenem Workflow. Die Apps existieren **neben** ZCode: ZCode für den Multi-Provider-Workflow, die Vibe-Apps für ein Modell, einen Arbeitsbereich, einen Partner.

## Highlights

- **Eigene Identität und Daten:** separate Persona, eigenes Datenverzeichnis und eigene Sitzungsdatenbank pro Vibe-App — keine geteilten Chats, Aufgaben oder Zugangsdaten mit Schwester-Apps.
- **Umziehen ohne Verlust der Historie:** einen Arbeitsbereichsordner neu verknüpfen oder eine einzelne Aufgabe zwischen Projekten verschieben; Sitzungen, Aufgaben, Gruppen, Automatisierungen, Archivstatus und Projektgedächtnis bleiben erhalten.
- **Archivansicht:** Aufgaben archivieren und aus der Archivansicht wiederherstellen.
- **Automatisierungsfreundlich:** geplante Aufgaben, die ohne Ziel-Thread erstellt wurden, binden sich an ihren ersten Thread und verwenden ihn weiter.
- **Ausgearbeitete UI:** mitgelieferte Schriftarten Ubuntu, JetBrains Mono, Noto CJK und Noto Color Emoji; Emoji-Auswahl im Composer (`Shift+Alt+E`); sechs UI-Sprachen.

## Downloads

Installationsprogramme für macOS, Windows und Linux werden unter [Releases](../../releases) veröffentlicht. Der integrierte Updater prüft dieses Repository.

## Aus dem Quellcode bauen

Erfordert Git, Node.js **24.14.0** und pnpm **10.33.2** (siehe `mise.toml`).

```bash
pnpm bootstrap
# run the MiniVibe flavor in dev
pnpm dev:desktop:mini
# package (MiniVibe flavor)
ZCODE_MINI_IDENTITY=1 pnpm bundle:desktop -- --os linux --arch x64
```

## MiniMax-API-Schlüssel und Endpunkt

MiniMax verwendet je nach Region und Abrechnungsprodukt separate Schlüssel/Endpunkte. Wenn MiniVibe
`401 invalid api key` meldet, passt der Schlüssel nicht zum ausgewählten Endpunkt:

- **International** (`platform.minimax.io`): `https://api.minimax.io/anthropic` — Standard-
  MiniMax-Vorlage in MiniVibe. Verwenden Sie hier internationale M-Plan-Schlüssel (`sk-cp…`) oder
  Pay-as-you-go-Schlüssel (`sk-ap1…`).
- **China** (`platform.minimaxi.com`): `https://api.minimaxi.com/anthropic` — wählen Sie die
  China-Vorlage oder setzen Sie diese Base URL in den Anbietereinstellungen.
- **China M Plan** (`platform.minimax.cn`): `https://api.minimax.cn/anthropic`.

Die Standardvorlage ist die internationale. Vibe-Flavor-Builds verwenden ihre gebündelte
Anbieterkonfiguration und deaktivieren Remote-Aktualisierungen der integrierten Konfiguration, sodass
Upstream-Releases diese Endpunkte nicht überschreiben können.

## Lizenz & Namensnennung

Basiert auf ZCode (Apache-2.0); Lizenz und NOTICE bleiben erhalten. MiniVibe ist ein unabhängiges Projekt und steht in keiner Verbindung zu ZCode/Z.ai oder MiniMax. MiniMax ist eine Marke ihres Inhabers; das Logo wird mit Erlaubnis des Betreibers verwendet.
