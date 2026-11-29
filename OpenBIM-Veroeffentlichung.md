---
layout: default
---

[← Zur Übersicht](./)

# Veröffentlichung und Pflege

Stand: **29.11.2026**<br>
Status: **Statische GitHub-Pages-Veröffentlichung.** Diese Seite beschreibt den Weg der Dokumentation ins öffentliche Web.

## 1. Aktueller Weg

Die Open-BIM-Dokumentation wird als statische Website über **GitHub Pages** veröffentlicht. Veröffentlicht werden nur die Dokumentationsseiten. Der BauReady-Anwendungscode bleibt im privaten Repository.

| Ort                                             | Zweck                                                   |
| ----------------------------------------------- | ------------------------------------------------------- |
| <https://webjungle.github.io/BauReady-OpenBIM/> | Öffentliche HTML-Fassung                                |
| `webjungle/BauReady-OpenBIM`                    | Öffentliches Repository mit den veröffentlichten Seiten |
| `wiki/openbim/` im BauReady-Repository          | Quelle der Wahrheit                                     |
| `wiki/openbim/OpenBIM-*.md`                     | Einzelne Wiki-Seiten                                    |

## 2. Warum nicht das GitHub-Wiki?

GitHub Free erlaubt **Wikis in privaten Repositories** nicht. Beim Aktivieren erscheint:

> Upgrade to GitHub Pro or make this repository public to enable this feature.

Das BauReady-Repository enthält den Anwendungscode und soll privat bleiben. Deshalb wird nicht das Repository öffentlich gemacht und kein kostenpflichtiges Upgrade vorausgesetzt. Stattdessen werden ausschliesslich die freigegebenen Dokumentationsseiten in ein separates öffentliches Repository veröffentlicht und dort als statisches HTML ausgeliefert.

## 3. Veröffentlichung

1. Die Quelle unter `wiki/openbim/` ändern und prüfen.
2. Die Seiten in das öffentliche Dokumentations-Repository übertragen.
3. `Home.md` wird dort zu `index.md`.
4. Interne Links bleiben relative Markdown-Links; GitHub Pages wandelt sie beim Build in HTML-Links um.
5. Änderungen committen und pushen.
6. GitHub Pages baut die Markdown-Seiten als statische HTML-Seiten.

Die veröffentlichte Fassung ist eine Kopie. Änderungen werden zuerst in `wiki/openbim/` gemacht und danach übertragen. Es gibt keinen automatischen Sync.

## 4. Pflege

- **Quelle der Wahrheit:** `wiki/openbim/` im BauReady-Repository.
- **Öffentliche Kopie:** `webjungle/BauReady-OpenBIM`.
- **Prüfung:** bei jeder Änderung an IFC-Worker, BCF-Export, Projektablage oder neuen Standardsversionen.
- **Mindestens:** Standardversion, Datum, BauReady-Beleg und offene Punkte nachführen.
- **Keine stillen Anpassungen:** Wenn eine Fähigkeit noch nicht belegt ist, bleibt der Status «offen» oder «nicht geprüft».
- **Keine Konformitätsaussage:** Die Veröffentlichung ist keine Zertifizierung.

## 5. Was nicht veröffentlicht wird

- private IFC-/Projektmodelle,
- Zugangsdaten, Tokens, `.env`-Inhalte,
- interne Logs oder Screenshots mit Kundendaten,
- unbestätigte Konformitätsaussagen,
- Personenbezug ohne Freigabe.

## 6. Nach der Veröffentlichung

- [ ] Die Startseite ist unter der Pages-URL erreichbar.
- [ ] Alle Seiten sind vorhanden.
- [ ] Die Links aus der Startseite funktionieren.
- [ ] Der Stand `29.11.2026` ist sichtbar.
- [ ] Die Statuslegende ist erklärt.
- [ ] Keine Seite behauptet eine Zertifizierung.
- [ ] Quellen und Recherchegrenzen sind verlinkt.
- [ ] Ein Verantwortlicher für die Pflege ist benannt.

## 7. Wenn GitHub Pages nicht verfügbar ist

Dann bleibt `wiki/openbim/` die Arbeitsgrundlage. Für eine externe Veröffentlichung braucht es entweder:

- ein öffentliches Dokumentations-Repository mit GitHub Pages,
- einen anderen ausdrücklich freigegebenen statischen Host,
- oder eine geschützte Auslieferung innerhalb der BauReady-Anwendung.

Ohne diese Freigabe bleibt der Status **«Dokumentation vorbereitet, nicht veröffentlicht»**.
