---
layout: default
---

<!-- openbim-source-hash: 3f04a33a2bb28f4a -->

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

1. Die Quelle unter `wiki/openbim/` ändern, prüfen und **committen**.
2. Im BauReady-Repository `pnpm docs:openbim` ausführen.
3. Das Skript prüft alle 14 Seiten und internen Links, erzeugt die Docs-Kopie, committet und pusht sie und prüft anschliessend den Pages-Build samt allen öffentlichen Seiten.
4. `Home.md` wird in der Kopie zu `index.md`; interne Links bleiben relative Markdown-Links und werden von GitHub Pages in HTML-Links umgewandelt.
5. Mit `pnpm docs:openbim:check` lässt sich die Quelle und die lokale Docs-Kopie prüfen, ohne etwas zu schreiben oder zu pushen.

Die veröffentlichte Fassung ist eine Kopie. Änderungen werden zuerst in `wiki/openbim/` gemacht und danach über den Befehl übertragen. Der vollständige Sync verlangt eine saubere, committed Quelle und ein sauberes Docs-Repo.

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
