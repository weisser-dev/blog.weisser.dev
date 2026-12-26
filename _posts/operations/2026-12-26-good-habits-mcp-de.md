---
title: "GoodHabitsMCP: Spazieren gehen und Tokens für die eigenen KI-Agenten verdienen"
date: 2026-12-26
lang: de
ref: good-habits-mcp
categories: [operations]
tags: [mcp, ai-agents, habits, health, open-source, deutsch]
read_time: true
---

Die Arbeit mit KI-Agenten legt man schwer aus der Hand. Ein Prompt geht immer noch, und Spaziergang, Sport und Wäsche warten bis morgen. Eine Habit-App ist nur eine weitere Sache, die man vergisst, der Agent dagegen ist jeden Tag da.

Angefangen hat es als eine Regel in meinen Agenten-Anweisungen: Frag vor einer neuen Aufgabe, ob ich heute etwas im Haushalt gemacht habe, und wenn nicht, frag in 45 Minuten noch einmal. Das half, nur fragte jede Sitzung für sich und zufällig. [GoodHabitsMCP](https://github.com/weisser-dev/good-habits-mcp) macht daraus einen kleinen lokalen Server, den sich alle Agenten teilen.

![GoodHabitsMCP dashboard with earned tokens, two AI subscriptions and the quests of the week](/assets/img/projects/good-habits-dashboard.png){: width="420"}

## So funktioniert es

Man trägt seine KI-Abos ein, die eigenen Quests (Spaziergang, Sport, Haushalt) und wie oft pro Woche man sie machen will. Jedes Abo bringt pro Reset-Fenster einige *Quest-Tokens* mit. Eine kleine Aufgabe kostet 1, eine mittlere 2, eine große 4. Sind die enthaltenen Tokens aufgebraucht, gibt man die aus, die man sich mit Quests verdient hat.

## Anstupsen, ohne im Weg zu stehen

Die Regeln sind wichtiger als der Code:

- Laufende Arbeit wird nie blockiert, berechnet oder unterbrochen.
- Eine Quest wird nur bei einer neuen Anfrage von dir angeboten, wenn 80 % der Tokens verbraucht sind.
- Mindestens 45 Minuten zwischen zwei Fragen, höchstens vier am Tag, keine zwischen Mitternacht und sechs Uhr.
- Alle Pflicht-Quests der Woche erledigt: KI-Aufgaben sind bis Montag frei.
- Ein Force-Skip-Knopf im Dashboard, denn manchmal ist die Deadline echt.

Für Quests mit Fotonachweis lädt man ein Bild im Dashboard hoch. Die Ortsdaten werden entfernt, das Foto bleibt lokal, geht an kein Modell und wird nicht bewertet.

## Was es nicht ist

Ein Anstupser, keine Sperre. Es funktioniert, weil Agenten Anweisungen befolgen und weil man ehrlich zu sich selbst ist. Ein MCP-Server kann die echten Nutzungslimits nicht auslesen, die Quest-Tokens sind also selbst gewählte Zahlen. Medizinische Hilfe ist es auch nicht.

## Ausprobieren

```sh
npm install -g github:weisser-dev/good-habits-mcp#v0.1.0
good-habits init --preset new-year
claude mcp add --scope user good-habits -- good-habits mcp
```

Nötig ist Node.js 20 oder neuer. Codex, Cursor und andere MCP-Clients gehen auch. Alles bleibt auf dem eigenen Rechner: kein Konto, keine Telemetrie. Es gibt eine [Live-Demo](https://weisser-dev.github.io/good-habits-mcp/) mit den echten Regeln, das [Repository](https://github.com/weisser-dev/good-habits-mcp) ist MIT-lizenziert. Die Oberfläche im Bild ist auf Englisch.
