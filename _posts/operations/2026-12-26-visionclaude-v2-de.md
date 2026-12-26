---
title: "VisionClaude v2: Handy oder Meta-Brille als Augen und Ohren für Claude Code"
date: 2026-12-26
lang: de
ref: visionclaude-v2
categories: [operations]
tags: [mcp, claude, ai-agents, wearables, open-source, deutsch]
read_time: true
---

[VisionClaude](https://github.com/mrdulasolutions/visionclaude) von [@mrdulasolutions](https://github.com/mrdulasolutions) verbindet ein Handy oder eine Meta-Ray-Ban-Brille mit einer laufenden Claude-Code-Sitzung. Man richtet die Kamera auf etwas und fragt danach, Claude antwortet per Sprache und kann dabei die MCP-Tools und Skills dieser Sitzung nutzen. Das Original hatte seit Mai 2026 keine Commits mehr und offene Pull Requests blieben unbeantwortet, deshalb habe ich es als [VisionClaude v2](https://github.com/weisser-dev/visionclaude-v2) fortgeführt.

```
iPhone / Android / Brille  ->  Channel-Server (MCP)  ->  Claude Code
     Kamera + Stimme               WebSocket              eigene Tools und Skills
```

## Warum der Weg über einen Channel

Spannend daran ist, dass es nicht noch eine Assistenten-App mit eigenem Prompt und eigener kleiner Werkzeugkiste ist. Das Handy spricht mit einem MCP-Channel-Server, und der füttert die vorhandene Claude-Code-Sitzung. Alles, was die Sitzung kann, lässt sich per Sprache anfragen, mit Kamerabild dazu.

## Was v2 ergänzt

- **Sprachauswahl** für Spracherkennung, Apple-Stimmen und Claudes Antworten.
- **Eine deutsche App** neben der englischen.
- **Modellwahl** (Sonnet, Opus, Haiku) vom Handy aus, direkt für die laufende Sitzung.
- **Ein Docker-Image**, um den Channel-Modus auf einem Heimserver zu betreiben, plus TLS hinter einem Reverse Proxy.
- **Meta Wearables SDK 1.2.0** und eine **Android-App** für die Handykamera. Die Brille wird unter Android noch nicht unterstützt.
- **Sicherheitsfixes** im Channel-Server.

Das Protokoll ist gleich geblieben, bestehende Setups funktionieren weiter.

## Gebaut auf der Arbeit anderer

Ein großer Teil von v2 ist Community-Arbeit, die schon da war: Ich habe offene Pull Requests aus dem Original übernommen und Änderungen aus Forks eingesammelt, die ursprünglichen Autoren stehen weiter in den Commit-Nachrichten. Die [README](https://github.com/weisser-dev/visionclaude-v2#merged-from-the-original-repository) listet auf, wer was beigetragen hat, und auch, welchen Pull Request ich nicht übernommen habe und warum.

## Vor dem Ausprobieren

Kamera und Stimme als Eingang in einen Agenten, der Werkzeuge benutzen darf, verdienen etwas Vorsicht. Das Channel-Token regelt den Zugriff auf die Sitzung, und Text in einem Kamerabild kann versuchen, Claude Anweisungen zu geben. Die Rückfragen vor Aktionen sollten an bleiben, den freihändigen Modus nur in einem privaten Netz nutzen, das man selbst kontrolliert. Kamerabilder gehen wie jede Nachricht an Claude, also lohnt ein Blick darauf, wer und was im Bild ist.

Die [Projektseite](https://weisser-dev.github.io/visionclaude-v2/) zeigt eine Vorschau, das [Repository](https://github.com/weisser-dev/visionclaude-v2) enthält die Einrichtung. MIT-lizenziert und weder mit Anthropic noch mit Meta verbunden. Als Nächstes geplant: Antworten auf dem Meta Ray-Ban Display und Gestensteuerung.
