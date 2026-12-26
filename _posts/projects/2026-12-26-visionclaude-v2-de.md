---
title: "VisionClaude v2: Meine Claude-Code-Sitzung bekommt Augen, Ohren und meine Sprache"
date: 2026-12-26
lang: de
ref: visionclaude-v2
categories: [projects]
tags: [wearables, claude-code, agents, open-source, homelab, tailscale, deutsch]
read_time: true
---

In meinem Beitrag über [Wearables für Coding-Agenten](/blog/2026/11/14/wearables-and-coding-agents-de/) ging es darum, einem Agenten von einer Brille aus zu folgen. Da sprach der Agent zu mir. Dieses Projekt geht in die andere Richtung: Der Agent sieht, was ich sehe.

[VisionClaude](https://github.com/mrdulasolutions/visionclaude) von [@mrdulasolutions](https://github.com/mrdulasolutions) kann das bereits. Eine iPhone-App schickt ein Kamerabild und meine gesprochene Frage an einen kleinen Channel-Server. Der Server gibt beides an eine laufende Claude-Code-Sitzung weiter, und die Antwort kommt als Sprache zurück. Weil es meine eigene Claude-Code-Sitzung ist, kann die Antwort alle MCP-Tools und Skills nutzen, die ich schon habe.

Das Projekt hat 447 Sterne und 114 Forks, aber seit Mai 2026 keine Commits mehr, und auf die offenen Pull Requests hat niemand geantwortet. Deshalb habe ich es als **[VisionClaude v2](https://github.com/weisser-dev/visionclaude-v2)** übernommen.

![Die Projektseite von VisionClaude v2 mit einer Konzeptvorschau der Brillenansicht: eine Speisekarte durch die Gläser gesehen und eine kurze Antwortkarte im rechten Glas.]({{ '/assets/img/projects/visionclaude-v2/visionclaude-v2-page-de.jpg' | relative_url }})

*Screenshot der [Projektseite](https://weisser-dev.github.io/visionclaude-v2/). Die Karte im Glas ist ein Konzept für die Meta Ray-Ban Display; heute wird die Antwort gesprochen.*

## So funktioniert es

Die App spricht mit keinem eigenen Cloud-Dienst. Sie verbindet sich per WebSocket mit dem Channel-Server, der neben Claude Code als MCP-Server mit der experimentellen Fähigkeit `claude/channel` läuft. Jede Nachricht kommt in der Sitzung als Event an, mit dem Text, dem Pfad zum Bild und ein paar Attributen. Claude antwortet über ein `reply`-Tool, und der Server macht daraus Audio von ElevenLabs oder lässt das Handy die Antwort vorlesen.

So bleibt das Wichtige, wo es war: Modellverbindung, Login, Tools und Berechtigungen bleiben bei Claude Code. Das Handy ist nur Kamera, Mikrofon und Lautsprecher.

## Ein verwaistes Projekt übernehmen

Angefangen habe ich mit den sechs offenen Pull Requests im ursprünglichen Repository:

- **Gemergt:** Sicherheitskorrekturen im Channel-Server ([#6](https://github.com/mrdulasolutions/visionclaude/pull/6)), das Entfernen eingecheckter lokaler Konfiguration ([#8](https://github.com/mrdulasolutions/visionclaude/pull/8)), der Umstieg auf das Meta Wearables SDK 1.2.0 mit Unterstützung für die Oakley Meta HSTN ([#12](https://github.com/mrdulasolutions/visionclaude/pull/12)) und eine Android-App ([#7](https://github.com/mrdulasolutions/visionclaude/pull/7)).
- **Überholt:** eine frühere Portierung auf SDK 1.1.1 ([#10](https://github.com/mrdulasolutions/visionclaude/pull/10)), weil #12 denselben Weg mit einem neueren SDK geht.
- **Nicht gemergt:** ein Web-Client ([#11](https://github.com/mrdulasolutions/visionclaude/pull/11)), der standardmäßig jede Nachricht samt Bild an einen anderen lokalen Dienst weiterschickte und einen Endpunkt ohne Token-Prüfung ergänzte.

Zu jedem habe ich einen Kommentar hinterlassen, damit die Autorinnen und Autoren wissen, wo ihre Arbeit gelandet ist.

Danach habe ich die Forks durchgesehen. Von 114 hatten 52 eigene Commits, die meisten davon aber nur einen GitHub-Actions-Workflow für eine unsignierte IPA oder eine festgelegte SDK-Version: Alle sind am selben Build-Problem hängen geblieben. Einige wenige hatten echte Verbesserungen, und die habe ich übernommen, mit den ursprünglichen Autoren in der Commit-Historie: eine Korrektur für WebSocket-Verbindungen, die sich bei jedem Neuverbinden verdoppelten, HTTP über Tailscale MagicDNS, „Stopp“ sagen zum Unterbrechen, einen Modus „Lesen & Übersetzen“ und die Idee, zum Sprechen auf die Brille zu tippen.

## Was v2 dazubringt

**Deine Sprache.** Die ursprüngliche App konnte nur Englisch. v2 folgt der Sprache des Handys: Spracherkennung, Apple-Stimme und Claudes Antwort. Jede Nachricht trägt ein Attribut `lang`, und der Channel weist Claude an, in dieser Sprache zu antworten, auch wenn der Prompt des Modus oder der Text im Bild in einer anderen Sprache ist. Die Oberfläche der App gibt es auf Deutsch.

**Modellauswahl in der App.** Sonnet, Opus oder Haiku, mit einem Tippen in den Einstellungen. Der Server schaltet die laufende Sitzung um, indem er `/model` in ihr Terminal tippt, und speichert die Wahl für den nächsten Start. Für Sprache nehme ich standardmäßig Sonnet: Wer etwas anschaut und auf die Antwort wartet, empfindet ein paar Sekunden schnell als lang.

**Ein Heimserver statt eines Laptops.** Die ursprüngliche Einrichtung geht von einem Mac auf dem Schreibtisch aus. Ich lasse den Channel in einem Docker-Container auf meinem Heimserver laufen: Claude Code mit meinem Abo-Login in tmux, eine Neustart-Schleife und ein Healthcheck. Mit Port 443 nutzt die App `https` und `wss`, damit läuft sie hinter Caddy oder `tailscale serve`, und das Handy erreicht den Server von überall im Tailnet.

## Die Rückfrage, die ich nicht automatisiert habe

Channels sind eine Research Preview. Wer Claude Code mit einem Channel startet, der nicht auf der freigegebenen Liste steht, braucht das Flag `--dangerously-load-development-channels`, und Claude Code fragt bei jedem Start nach einer Bestätigung.

Auf einem Server heißt das: Nach jedem Neustart des Containers muss jemand Enter drücken. Mit `tmux send-keys` hätte ich das automatisieren können, und ich habe mich dagegen entschieden. Die Rückfrage ist eine Sicherheitsabfrage für die Person, die die Sitzung betreibt, und ein Skript, das immer Ja sagt, schaltet sie ab. Stattdessen meldet es der Healthcheck des Containers: `docker ps` zeigt ihn als unhealthy, mit dem Grund „Wartet auf Bestätigung der Development-Channel-Warnung“. Das ist ein kleines Ärgernis, aber ein ehrliches.

## Was noch nicht fertig ist

- Die Brillen laufen mit dem neuen SDK im Entwicklermodus, aber ich habe nicht jedes Modell getestet. Die Android-App kam als Pull Request; selbst ausprobiert habe ich sie nicht.
- Die Unterstützung für die Meta Ray-Ban Display ist ein Plan, kein Feature. Ein Fork zeichnet bereits Antwortkarten mit Metas Display-API, das ist der beste Ausgangspunkt. Gesten mit dem Meta Neural Band kommen danach; ein Tippen auf die Brille unterbricht schon heute oder schaltet das Zuhören um.
- Zur Installation muss man die iOS-App noch mit Xcode bauen. Auf einem eigenen Branch skizziere ich einen npm-Installer für den Server und denke über TestFlight und den App Store nach. Eine kostenpflichtige App würde den eigenen Rechner mit Claude Code nicht ersetzen, und „Claude“ im App-Namen ist eine Markenfrage, die vorher geklärt sein muss.

## Wie es zu OpenGlassUI passt

[OpenGlassUI](https://github.com/weisser-dev/openglassui) ist meine Oberfläche, um Agenten auf der Brille zu folgen: Was wartet, was braucht eine Entscheidung. VisionClaude v2 ist die Eingabeseite: Kamera und Sprache in eine Claude-Code-Sitzung. Ich würde die beiden gern auf dem Display zusammenbringen, aber heute sind es getrennte Projekte mit eigenen Grenzen.

Wer Claude Code und ein Handy hat, kann [VisionClaude v2 ausprobieren](https://github.com/weisser-dev/visionclaude-v2). Issues und Pull Requests sind willkommen, und die [Projektseite](https://weisser-dev.github.io/visionclaude-v2/) zeigt die Vorschau der Brillenansicht. Es ist ein unabhängiges Open-Source-Projekt und steht in keiner Verbindung zu Anthropic oder Meta.

## Quellen

- VisionClaude, [ursprüngliches Repository](https://github.com/mrdulasolutions/visionclaude), abgerufen am 26. Dezember 2026.
- VisionClaude v2, [Repository](https://github.com/weisser-dev/visionclaude-v2) und [Projektseite](https://weisser-dev.github.io/visionclaude-v2/), abgerufen am 26. Dezember 2026.
- Meta, [Wearables Device Access Toolkit für iOS](https://github.com/meta/meta-wearables-dat-ios), Repository, abgerufen am 26. Dezember 2026.
