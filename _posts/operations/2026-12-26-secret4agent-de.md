---
title: "secret4agent: Einem KI-Agenten ein Secret geben, ohne es in den Chat zu kopieren"
date: 2026-12-26
lang: de
ref: secret4agent
categories: [operations]
tags: [mcp, secrets, security, ai-agents, self-hosted, open-source, deutsch]
read_time: true
---

Früher oder später stößt jedes Agenten-Setup an dieselbe Stelle: Der Agent braucht einen API-Key oder ein Passwort. In den Chat kopiert, liegt es im Verlauf und im Modell-Kontext. In eine Datei geschrieben und den Pfad genannt, kann der Agent die Datei lesen und den Wert wiederholen. [secret4agent](https://github.com/weisser-dev/secret4agent) holt den Wert aus dem Gespräch heraus.

## So funktioniert es

1. Der Agent ruft `request_secret` mit Name, Zweck und Ziel auf, zum Beispiel einer `.env`-Datei.
2. Ich bekomme einen Link und sehe, wer was wozu will. Den Wert trage ich in ein maskiertes Feld ein, oder ich lehne ab.
3. Der Browser verschlüsselt den Wert für einen Schlüssel, den der anfragende Daemon erzeugt hat. Das Relay speichert nur Geheimtext.
4. Der Daemon löst ihn genau einmal ein, schreibt ihn mit Modus `0600` ans Ziel und meldet eine Quittung.
5. Der Geheimtext wird gelöscht. Nicht genutzte Anfragen verfallen standardmäßig nach 15 Minuten.

Der Agent erfährt den Namen des Secrets und dass es angekommen ist, nie den Wert.

## Die andere Richtung

Manchmal erzeugt der Agent ein Zugangsdatum, das ich brauche, etwa das Admin-Passwort eines frisch eingerichteten Dienstes. `deliver_secret` erzeugt oder liest es auf der Daemon-Seite und liefert einen Link zum einmaligen Ansehen. Der Schlüssel steckt im Fragment des Links, das Browser nicht an den Server schicken.

## Wo die Grenzen liegen

Es lohnt sich, genau zu sagen, was das schützt und was nicht. Der Daemon, ein normales Programm und nicht das Modell, kennt den Wert für einen Moment. Der Einmal-Link funktioniert für die Person, die ihn zuerst öffnet, auch für einen Agenten, der die Anweisung ignoriert, das nicht zu tun. Und ein Agent mit vollem Zugriff auf den Rechner kann die Zieldatei hinterher trotzdem lesen. secret4agent hält Secrets aus Chats, Verläufen und Logs heraus; es ist keine Sandbox und kein Passwortmanager.

## Betrieb

Das Relay ist ein kleiner Container ohne npm-Abhängigkeiten, gedacht für LAN oder VPN hinter TLS und einem Login. Es spricht MCP, Claude Code, Codex und andere Clients können es also nutzen, dazu gibt es eine Kommandozeile.

```sh
docker compose up -d
claude mcp add secret4agent --scope user \
  -e S4A_RELAY=https://secret.example.lan \
  -e S4A_ALLOWED_DIRS=/srv/app \
  -- node /opt/secret4agent/bin/secret4agent.js mcp
```

Es ist eine frühe Version (0.3.0), MIT-lizenziert. Im [Repository](https://github.com/weisser-dev/secret4agent) stehen das Bedrohungsmodell und die komplette Einrichtung.
