---
title: "Retro-Gaming auf altem Fire TV, gebaut mit Claude: zuerst PS1 und Atari"
date: 2026-12-15
lang: de
ref: retro-gaming-on-fire-tv-with-claude
categories: [operations]
tags: [fire-tv, homelab, retro-gaming, emulation, claude, ki-agenten, deutsch]
read_time: true
---

Ich habe einen alten Fire-TV-Stick, der seinen Platz im Regal verlor, sobald Jellyfin für echtes Fernsehen und Filme übernommen hat. Statt ihn in einer Schublade verschwinden zu lassen, sollte er eine Sache gut können: klassische PlayStation- und Atari-Spiele laden, ohne dass ich einen Laptop anschließe oder eine alte Konsole hervorkrame. Alles unten ist der private, nur im LAN erreichbare Aufbau, den ich dafür mit Claude gebaut habe – kein öffentliches Repository, keine Screenshots, nur das Vorgehen, denn die interessanten Teile sind die Entscheidungen, nicht die Oberfläche.

## Erst die Dateistruktur, dann der Katalog

Bevor überhaupt Code entstand, haben Claude und ich uns auf eine Regel geeinigt: Die Liste der verfügbaren Spiele darf nie etwas sein, das von Hand in eine Konfigurationsdatei getippt wird. Stattdessen bekommt jedes System genau zwei Ordner auf der NAS – `roms` und `bios` – benannt nach dem System selbst (`atari2600`, `atari5200`, `atari7800`, `ps1` und so weiter). Eine kleine, selbst gehostete Weboberfläche liest diese Ordner einfach direkt aus. Eine ROM reinlegen, und sie taucht auf; löschen, und sie ist weg. Keine Datenbank, die aus dem Takt mit der Platte geraten kann, und kein Schritt, bei dem ich (oder ein Agent) vergessen könnte, ein neues Spiel einzutragen.

Im Nachhinein klingt das selbstverständlich, aber genau diese Entscheidung hat alles Weitere handhabbar gemacht: Sobald "was es gibt" einfach "was auf der Platte liegt" bedeutet, kann ein Agent über fehlende BIOS-Dateien, kaputte Dateinamen oder doppelte Titel nachdenken, indem er dieselben Ordner ansieht, die auch ein Mensch ansehen würde.

## Atari läuft komplett im Browser – PS1 nicht

Atari 2600, 5200 und 7800 laufen über WebAssembly-Emulatorkerne, die direkt in die Seite geladen werden. Der 2600 braucht gar keine BIOS-Datei; 5200 und 7800 haben jeweils eine optionale BIOS-Datei, die Genauigkeit und Bootverhalten verbessert, wenn sie vorhanden ist, mit einem eingebauten Ersatz, falls sie fehlt. Sobald die Seite einen Kern geladen hat, passiert alles im Browser – kein Server-Hin-und-Her pro Bild, was auf so schwacher Hardware wie einem Fire TV viel ausmacht.

Bei PS1 sieht es anders aus. Derselbe Browser-Ansatz funktioniert technisch auch hier, aber der eingebaute Browser eines Fire TV (seine WebView) hat eine enge Speichergrenze und kein echtes Threading, und das Ergebnis war im Test spürbar ruckelig – nicht kaputt, nur nicht gut genug, um wirklich Spaß zu machen. Genau hier hat sich Claude als Baupartner ganz konkret bezahlt gemacht: Statt "läuft, aber zäh" zu akzeptieren, haben wir uns angesehen, was im Homelab ohnehin schon vorhanden ist, und uns entschieden, PS1 stattdessen von dort zu streamen – genauso, wie ein paar neuere Konsolen im Haus bereits an andere Geräte gestreamt werden. Der Fire TV zeigt dann nur ein Videosignal an und schickt die Controller-Eingaben zurück; die eigentliche Emulation läuft auf einer Maschine, die dafür Luft hat. Alles rund um PS1 – BIOS-Handling eingeschlossen – folgt derselben plattenbasierten Konvention wie bei den Atari-Systemen, sodass ein Spiel zwischen "läuft lokal" und "wird gestreamt" umzuschalten eine Konfigurationsfrage war, kein Neuschreiben.

## Den Fire TV wie eine echte App wirken lassen

Der Startbildschirm eines Fire TV lässt sich keine beliebige Webseite wie eine App anheften, deshalb ist das letzte Puzzlestück eine dünne Wrapper-App: Sie öffnet dieselbe Seite im Vollbild und bildet Steuerkreuz und Tasten der Fernbedienung auf die Spieleingaben ab, sodass sich Einschalten und Spielauswahl wie jede andere App-Kachel anfühlt – keine Browser-Leiste, kein Tippen einer URL mit der Fernbedienung.

## Was Claude hier wirklich verändert hat

Der wirklich nützliche Teil der Zusammenarbeit mit einem Agenten war nicht das Schreiben des Emulator-Klebecodes – das ist gut erschlossenes Terrain. Es war, jemanden zum lauten Mitdenken über Hardwaregrenzen zu haben, die ich erst beim Testen entdeckt habe: Wie ruckelig ist "zu ruckelig" auf einer 2-GB-WebView, ändert eine BIOS-Datei überhaupt etwas, wenn ein Kern ohnehin einen Ersatz mitbringt, welche Systeme lohnen sich lokal gegenüber dem bereits vorhandenen Homelab-Spieleserver. Weil der gesamte Aufbau plattenbasiert und konfigurationsgetrieben ist statt fest verdrahtet, blieben diese Entscheidungen günstig zu überarbeiten, sobald wir PS1 tatsächlich ruckeln sahen, statt vorher zu raten, dass es so kommen würde.
