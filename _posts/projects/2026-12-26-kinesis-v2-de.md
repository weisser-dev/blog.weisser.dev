---
title: "kinesis-v2: Folien weiterwischen mit dem Meta Neural Band"
date: 2026-12-26
lang: de
ref: kinesis-v2
categories: [projects]
tags: [wearables, macos, claude-code, open-source, meta-neural-band, deutsch]
read_time: true
---

Das Meta Neural Band ist ein EMG-Armband: Es liest die Signale im Unterarm und macht aus einem Daumenwischen oder einem Zusammendrücken der Finger eine Eingabe. Gedacht ist es für die Ray-Ban-Display-Brille, aber das Band selbst ist einfach ein Bluetooth-Gerät. [kinesis](https://github.com/callbacked/kinesis) von [callbacked](https://github.com/callbacked) und Alex hat gezeigt, dass auch ein Mac es nutzen kann: zwischen Schreibtischen wischen, mit Zusammendrücken und Drehen die Lautstärke regeln, sogar ein Air Cursor und Handschrift.

Ich wollte vor allem eins: ohne Presenter durch eine Präsentation blättern. Dafür hatte kinesis keine Aktion, mit der neueren Firmware meines Bands koppelte es nicht, und seit dem 1. Oktober 2026 gab es im Repository keinen Commit mehr. Also habe ich es als **[kinesis-v2](https://github.com/weisser-dev/kinesis-v2)** weitergeführt.

![Die Projektseite von kinesis-v2: ein kurzer Pitch, ein Download-Button und das App-Fenster mit verbundenem Band und jeder Geste samt Mac-Aktion.]({{ '/assets/img/projects/kinesis-v2/kinesis-v2-page-en.jpg' | relative_url }})

*Die [Projektseite](https://weisser-dev.github.io/kinesis-v2/) mit dem App-Fenster im dunklen Modus.*

## Erst einmal koppeln

Mein erster Versuch endete bei „unsupported band input channel“. Neuere Band-Firmware öffnet ihre Eingabe auf L2CAP-PSM 129 statt 255 und verschlüsselt anders. [@hariDasu](https://github.com/hariDasu) hatte das schon in [#13](https://github.com/callbacked/kinesis/pull/13) gelöst, und [@dardevelin](https://github.com/dardevelin) hat einen Wiederverbindungsversuch für den Fehler „missing protobuf integer“ ergänzt, der danach auftreten kann ([#15](https://github.com/callbacked/kinesis/pull/15)). Auf keinen der beiden Pull Requests hatte jemand reagiert. Beide sind die Grundlage von v2.

Eine Einschränkung bleibt: Beim Koppeln mit kinesis wird der Mac Besitzer des Bands. Das Band löst sich von der Brille, und zurück geht es nur mit Werksreset und neuem Koppeln in der Meta-AI-App.

## Ein verwaistes Projekt übernehmen

Als das Band lief, bin ich den Rest des Projekts durchgegangen:

- **Pull Requests:** Die beiden offenen sind gemergt, und jeder hat einen Kommentar, wo die Arbeit jetzt weiterlebt.
- **Issues:** Vier waren offen. Zwei waren das Kopplungsproblem von oben, eins fragte, ob das Band ohne Brille funktioniert (ja), und eins betraf Handschrift auf neuerer Firmware. Jedes hat eine Antwort, die sagt, was behoben ist und was nicht am Gerät geprüft ist.
- **Forks:** Von 20 Forks hatten fünf eigene Commits. Übernommen habe ich die aufgenommenen Tastenkürzel, das Halten wie bei Push-to-Talk und die Pinch-Modi von [darushimo](https://github.com/darushimo/kinesis), die Suche der Handschrift-Einstellungen per Name von [matthewnau](https://github.com/matthewnau/kinesis) und die Aktionen Zurück, Vorwärts und Scrollen von [bedej](https://github.com/bedej/kinesis). Die Autorinnen und Autoren bleiben in der Commit-Historie. Ein Linux-Port und ein Fork, der nur CI enthält, bleiben, wo sie sind.

## Was v2 dazubringt

- **Präsentations-Aktionen:** nächste und vorherige Folie, schwarzer Bildschirm und Vollbild. Sie senden einfache Pfeiltasten und Buchstaben und funktionieren deshalb in PowerPoint, Keynote, PDF-Viewern und HTML-Präsentationen.
- **Fünf Sprachen:** Englisch, Deutsch, Spanisch, Russisch und Chinesisch. kinesis folgt der Sprache des Mac, oder du wählst eine nur für kinesis.
- **Updates:** Jeder Push auf `main` wird getestet, gebaut und als Release veröffentlicht, und die App meldet, wenn es ein neueres gibt.
- **Eigene Grafik:** Das Original zeigte Metas Produktfoto, das von der MIT-Lizenz ausgenommen war. v2 zeichnet das Band selbst.

Für Vorträge habe ich Wischen nach rechts und links auf die Folien gelegt, Halten des Mittelfingers auf Vollbild und doppeltes Tippen auf den nächsten Browser-Tab. Das Fenster darf hinter der Präsentation offen bleiben: kinesis schickt die Tasten an die App, die vorne ist.

## Notizen in der Brille

Als Nächstes reizt mich die andere Hälfte eines Presenters: die Sprechernotizen. Metas Web Apps für die Ray-Ban Display bekommen das Wischen des Bands als Pfeiltasten. Eine kleine Web App in der Brille kann also die Notizen der aktuellen Folie vom Mac holen und weiterblättern.

![Eine Vorschau der Brillenansicht: Folie 1 von 5, ein Timer und die Sprechernotizen im linken Glas, darunter die aktuelle Folie und Buttons zum Ausprobieren der Gesten.]({{ '/assets/img/projects/kinesis-v2/kinesis-v2-glasses-preview.jpg' | relative_url }})

*Die interaktive Vorschau auf der Projektseite. Sie ist ein Prototyp, den ich slide-band nenne; auf einer echten Brille lief er noch nicht.*

## Gebaut mit Claude Code

Das meiste entstand in einer langen Claude-Code-Sitzung. Agenten haben die Forks gelesen und jede Änderung in einem eigenen Klon ausprobiert, die Issues gesichtet, und vier von ihnen haben die Oberfläche parallel übersetzt. Das ging schnell, aber die Entscheidungen blieben bei mir: welche Forks ich übernehme, was ich auf fremden Repositories poste und wann ein Fix als erledigt gilt. Und manche Fragen konnte nur meine Hand am Band beantworten, angefangen damit, ob die Folien wirklich weiterspringen.

## Was noch fehlt

- Die Releases sind ad hoc signiert, nicht notarisiert. macOS will beim ersten Start einen Rechtsklick › Öffnen, und nach einem Update muss kinesis unter Bedienungshilfen neu erlaubt werden.
- Der Handschrift-Fix für umnummerierte Firmware ist gemergt und getestet, aber nicht auf jedem Band bestätigt.
- Die Notizen in der Brille sind ein Prototyp: noch kein Test auf echter Hardware, und Metas Web Apps brauchen eine öffentliche HTTPS-Adresse.

kinesis-v2 ist ein unabhängiges Open-Source-Projekt unter der MIT-Lizenz und nicht mit Meta verbunden. Wenn du ein Neural Band und einen Mac hast, [probier es aus](https://github.com/weisser-dev/kinesis-v2/releases/latest) und erzähl mir in einem Issue, was dein Band macht.

## Quellen

- kinesis, [ursprüngliches Repository](https://github.com/callbacked/kinesis), abgerufen am 26. Dezember 2026.
- kinesis-v2, [Repository](https://github.com/weisser-dev/kinesis-v2) und [Projektseite](https://weisser-dev.github.io/kinesis-v2/), abgerufen am 26. Dezember 2026.
- Meta, [Web Apps for Meta Ray-Ban Display: Input and navigation](https://wearables.developer.meta.com/docs/develop/webapps/build/input-and-navigation), abgerufen am 26. Dezember 2026.
