---
title: "OpenGlassUI trifft VisionClaude v2: Antwortkarten und Neural-Band-Gesten auf der Meta Ray-Ban Display"
date: 2026-12-27
lang: de
ref: openglassui-visionclaude-v2
categories: [projects]
tags: [wearables, claude-code, agents, open-source, homelab, tailscale, deutsch]
read_time: true
---

In meinem Beitrag über [Wearables für Coding-Agenten](/blog/2026/11/14/wearables-and-coding-agents-de/) habe ich [OpenGlassUI](https://github.com/weisser-dev/openglassui) vorgestellt: eine Oberfläche, um einem Agenten von der Brille aus zu folgen. Das ist die eine Richtung, der Agent spricht zu mir. [VisionClaude v2](/blog/2026/12/26/visionclaude-v2-de/), über das ich gestern geschrieben habe, ist die andere Richtung: Der Agent sieht, was ich sehe. Am Ende seiner Roadmap standen die Meta Ray-Ban Display und die Steuerung mit Gesten. In diesem Beitrag geht es um diesen Schritt und darum, was die beiden Projekte voneinander gelernt haben.

## Kurz zur Erinnerung: So funktioniert VisionClaude

Die App schickt ein Kamerabild und meine gesprochene Frage an einen kleinen Channel-Server. Der Server läuft neben Claude Code als MCP-Server mit der experimentellen Fähigkeit `claude/channel` und gibt beides an die laufende Sitzung weiter. Claude antwortet über ein `reply`-Tool, und die Antwort kommt als Sprache zurück. Modellverbindung, Login, Tools und Berechtigungen bleiben bei Claude Code. Das Handy ist nur Kamera, Mikrofon, Lautsprecher und jetzt auch Steuerung für das Display. Was hinter dem Projekt steckt, was v2 dazubringt und auf wessen Arbeit es aufbaut, steht im [ersten Beitrag](/blog/2026/12/26/visionclaude-v2-de/).

## Web-App oder native App

Der naheliegende nächste Schritt war das Display. OpenGlassUI zeigt Agenten bereits auf der Meta Ray-Ban Display und wird mit dem Neural Band bedient, also wollte ich zuerst dessen Ansatz übernehmen. OpenGlassUI ist eine **Web-App auf der Brille**: Meta AI installiert sie über eine URL, die Gesten des Bands kommen als Tastatur-Events an (Wischen als Pfeiltasten, ein Pinch als Enter, Zurück als Escape), und die Seite braucht über einen Tunnel eine öffentliche HTTPS-Adresse.

VisionClaude ist eine native iOS-App, die für die Brillenkamera bereits Metas Wearables Device Access Toolkit benutzt. Ein Blick in Version 1.2 dieser SDK zeigte experimentelle Module für genau das, was ich brauchte: **MWDATDisplay** zeichnet Text, Knöpfe, Bilder und Icons auf die Ray-Ban Display, und **MWDATInputs** meldet Gesten von Neural Band, Touchpad und Tasten als Events. Dazu kommen Module für Spracherkennung auf der Brille und Bewegungsdaten sowie ein Mock-Gerät zum Testen.

Das ändert die Architektur. Die Brille spricht über Bluetooth mit dem Handy; Tailscale braucht es nur noch zwischen Handy und Server. Keine Web-App auf der Brille, kein öffentlicher Tunnel.

![Die simulierte Meta Ray-Ban Display zeigt eine Antwortkarte von VisionClaude: Seite 1 von 3 mit einer Beschreibung einer deutschen Speisekarte und den Knöpfen Weiter und Fertig.]({{ '/assets/img/projects/visionclaude-v2/display-answer-card-de.jpg' | relative_url }})

*Antwortkarte von VisionClaude auf der simulierten Meta Ray-Ban Display der SDK. Auf der echten Brille noch nicht getestet.*

Das Display zeigt jetzt eine Startkarte mit dem aktuellen Modus und seinen Schnellaktionen, beim Sprechen das live mitgeschriebene Transkript, eine Karte während Claude nachdenkt, die Antwort in Seiten aufgeteilt und eine Fehlerkarte. Die Gesten:

| Geste | Wirkung |
|---|---|
| Hoch/runter wischen | Markierung zwischen den Knöpfen verschieben |
| Pinch | Markierten Knopf auslösen, etwa eine Frage zum aktuellen Kamerabild |
| Seitlich wischen | Modus wechseln oder in einer Antwort blättern |
| Zurück | Claude unterbrechen oder die Karte schließen |
| Touchpad tippen | Zuhören starten oder stoppen |

### Was aus OpenGlassUI übernommen wurde

Nicht der Code, sondern die Erfahrungen mit einem kleinen Display:

- **Kurze Seiten, die nie ein Wort zerschneiden.** Antworten werden am Satzende getrennt, so wie OpenGlassUI lange Antworten aufteilt, bevor es sie vorliest.
- **Die App führt den Fokus.** Im Simulator der SDK hat das Display beim Wischen weder die Markierung verschoben noch beim Pinch einen Knopf ausgelöst. Deshalb führt VisionClaude den Fokus selbst und ignoriert ein zweites Auslösen direkt nach dem ersten, falls die echte Brille den Knopf zusätzlich auslöst.
- **Nichts wird ohne Geste gesendet.** Eine Frage geht nur mit einem Pinch oder wenn ich spreche hinaus; das Display handelt nie von selbst.
- **Testen ohne Hardware.** OpenGlassUI hat einen Simulator im Browser; VisionClaude hat jetzt einen Brillen-Simulator für Debug-Builds, aufgebaut auf dem Mock-Gerät der SDK, mit Vorschau des Displays, Knöpfen für die Gesten und einem Testvideo als Kamera.

## Die Rückfrage, die ich nicht automatisiert habe

Channels sind eine Research Preview. Wer Claude Code mit einem Channel startet, der nicht auf der freigegebenen Liste steht, braucht das Flag `--dangerously-load-development-channels`, und Claude Code fragt bei jedem Start nach einer Bestätigung. Auf einem Server heißt das: Nach jedem Neustart des Containers muss jemand Enter drücken.

Mit `tmux send-keys` hätte ich das automatisieren können, und ich habe mich dagegen entschieden. Die Rückfrage ist eine Sicherheitsabfrage für die Person, die die Sitzung betreibt, und ein Skript, das immer Ja sagt, schaltet sie ab. Stattdessen meldet es der Healthcheck des Containers: `docker ps` zeigt ihn als unhealthy, mit dem Grund „Wartet auf Bestätigung der Development-Channel-Warnung“. Ein kleines Ärgernis, aber ein ehrliches.

## Was noch nicht fertig ist

- **Echte Hardware.** Die Karten im Display und die Gesten laufen im Simulator der SDK. Auf der echten Ray-Ban Display und mit dem Neural Band müssen sie noch getestet werden.
- **Andere Brillen und Android.** Die Brillenkamera läuft mit dem neuen SDK im Entwicklermodus, aber ich habe nicht jedes Modell getestet. Die Android-App kam als Pull Request; selbst ausprobiert habe ich sie nicht.
- **Installation.** Die iOS-App muss man noch mit Xcode bauen. Auf einem eigenen Branch skizziere ich einen npm-Installer für den Server und denke über TestFlight und den App Store nach. Eine kostenpflichtige App würde den eigenen Rechner mit Claude Code nicht ersetzen, und „Claude“ im App-Namen ist eine Markenfrage, die vorher geklärt sein muss.

## Wo sich die beiden Projekte treffen

OpenGlassUI und VisionClaude v2 gehen dieselbe Idee von zwei Seiten an. OpenGlassUI ist die Ausgabeseite: was wartet, was eine Entscheidung braucht, über Codex, Claude Code, Kiro und andere Agenten hinweg. VisionClaude ist die Eingabeseite: Kamera und Sprache in eine Claude-Code-Sitzung. Jetzt, wo VisionClaude Display und Gesten nativ beherrscht, liegt der nächste Schritt nahe: die Entscheidungen aus OpenGlassUI dorthin bringen, also eine Freigabe oder Rückfrage von Claude Code als Karte im Display, beantwortet mit einem Pinch.

Heute sind es getrennte Projekte mit eigenen Grenzen. Wer Claude Code und ein Handy hat, kann [VisionClaude v2 ausprobieren](https://github.com/weisser-dev/visionclaude-v2); wer Agenten vom Schreibtisch aus begleitet, findet in [OpenGlassUI](https://github.com/weisser-dev/openglassui) die andere Hälfte. Issues und Pull Requests sind in beiden willkommen. Beide sind unabhängige Open-Source-Projekte und stehen in keiner Verbindung zu Anthropic oder Meta.

## Quellen

- VisionClaude, [ursprüngliches Repository](https://github.com/mrdulasolutions/visionclaude), abgerufen am 26. Dezember 2026.
- VisionClaude v2, [Repository](https://github.com/weisser-dev/visionclaude-v2) und [Projektseite](https://weisser-dev.github.io/visionclaude-v2/), abgerufen am 26. Dezember 2026.
- OpenGlassUI, [README und Support-Matrix](https://github.com/weisser-dev/openglassui#readme), abgerufen am 26. Dezember 2026.
- Meta, [Wearables Device Access Toolkit für iOS](https://github.com/meta/meta-wearables-dat-ios), Repository und Changelog zu Version 1.2.0, abgerufen am 26. Dezember 2026.
