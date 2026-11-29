---
layout: default
---

# BauReady Open-BIM-Wiki

Stand: **29.11.2026**<br>
Status: **Entwurf und Analyse. Keine Konformitätserklärung, keine Zertifizierung, keine Freigabe für Ausschreibungen.**<br>
Geltung: Diese Wiki beschreibt Standards, den belegten BauReady-Stand und die nächsten Schritte. Sie ersetzt weder eine projektbezogene EIR-/BEP-Prüfung noch eine fachliche Abnahme.

## Kurzantwort

BauReady kann heute **einen Teil** von openBIM:

- IFC2X3, IFC4 und IFC4.3 für Vorschau und Kollisionsprüfung lesen, mit dokumentierten Sperren.
- BCF-XML-3.0-Pakete exportieren, gegen die offiziellen Schemata validiert.
- IFC lokal auf Syntax und Schema prüfen; das ist **nicht** der vollständige buildingSMART-IFC-Validator.

BauReady hat heute **keine belegte Implementierung** für:

- IDS 1.0, also die maschinenlesbare Prüfung von Informationsanforderungen.
- bSDD-Referenzen und die Erhaltung von `IfcClassification`-/`IfcClassificationReference`-Daten.
- BCF API 3.0 und die OpenCDE Foundation API.
- eine vollständige ISO-19650-CDE mit Status/Suitability, Revisions- und Klassifikationsmetadaten sowie formalen Zustandswechseln.
- IFC4.3-Alignment sowie lineare und grid-basierte Platzierungen im sicheren Schreibpfad.
- eine buildingSMART-IFC-Zertifizierung oder eine MVD-Zertifizierung.

**Deshalb ist BauReady heute nicht als Ganzes «Open-BIM-konform».** Die belegten Teilfähigkeiten sind nutzbar, aber sie decken die genannten Standards nicht vollständig ab. Eine pauschale Konformitätsaussage wäre ohne IDS-, bSDD-, CDE- und Zertifizierungsnachweis nicht haltbar.

## In 60 Sekunden

| Frage                           | Antwort                                                                                                                               |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Liest BauReady IFC?             | Ja, mehrere native Schemata; Vorschau und Kollision haben eigene Grenzen.                                                             |
| Schreibt BauReady IFC?          | Ja, für IFC2X3, IFC4 und IFC4X3_ADD2 mit lokalen Placements. Keine Schema-Migration, keine Alignment-Geometrie.                       |
| Prüft BauReady IDS?             | Nein. Es gibt keine `.ids`-Dateien, keinen Parser und keinen Checker im Arbeitsbaum.                                                  |
| Exportiert BauReady BCF?        | Ja, BCF-XML 3.0 mit XSD-Prüfung, Topics, Kommentaren, Kameras und Snapshots.                                                          |
| Importiert BauReady BCF?        | Nein, kein BCF-Import und keine BCF-API.                                                                                              |
| Nutzt BauReady bSDD?            | Nein. Der interne FDK-Katalog ist kein bSDD-Ersatz.                                                                                   |
| Ist BauReady ein ISO-19650-CDE? | Nein. Projektablage, Revisionen, Rechte und Audit sind vorhanden; Status/Suitability, Klassifikation und formale CDE-Zustände fehlen. |
| Ist BauReady IFC-zertifiziert?  | Nein. Es gibt keine entsprechende Zertifizierung.                                                                                     |

## Lesewege

| Rolle                        | Empfohlene Reihenfolge                                                                                                                                                                                                                                                                                                        |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Entscheidung / Ausschreibung | [Plan](./OpenBIM-Plan.html) → [BauReady-Abgleich](./OpenBIM-BauReady-Abgleich.html) → [Lücken und Roadmap](./OpenBIM-Luecken-und-Roadmap.html)                                                                    |
| BIM-Koordination             | [Standards-Übersicht](./OpenBIM-Standards.html) → [IFC](./OpenBIM-IFC.html) → [IDS](./OpenBIM-IDS.html) → [BCF](./OpenBIM-BCF.html)                                           |
| Entwicklung                  | [BauReady-Abgleich](./OpenBIM-BauReady-Abgleich.html) → [Roadmap](./OpenBIM-Luecken-und-Roadmap.html) → [IDS-MVP](./OpenBIM-IDS-MVP.html) → [Quellen](./OpenBIM-Quellen.html) |
| Schweiz / ISO 19650          | [Schweiz und ISO 19650](./OpenBIM-Schweiz-und-ISO-19650.html)                                                                                                                                                                                                                             |

## Seiten

| Seite                                                                                             | Inhalt                                                                                     |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [Plan](./OpenBIM-Plan.html)                                   | Auftrag, Kurzresultat, Standard-Matrix, Zielbild, Roadmap, Risiken und Abnahmegrenzen.     |
| [Standards-Übersicht](./OpenBIM-Standards.html)               | IFC, IDS, BCF, bSDD, Validierung, ISO 19650, LOIN und IDM; was normativ ist und was nicht. |
| [IFC](./OpenBIM-IFC.html)                                     | IFC 4.3, Schemata, MVD, Dateiformate und die belegte BauReady-Teilmenge.                   |
| [IDS](./OpenBIM-IDS.html)                                     | IDS 1.0, Aufbau, Prüfung versus Audit, Softwareliste und die BauReady-Lücke.               |
| [IDS-1.0-MVP](./OpenBIM-IDS-MVP.html)                         | Konkreter MVP-Plan: Umfang, Architektur, API, UI, Testmatrix, Risiken und Abnahme.         |
| [BCF](./OpenBIM-BCF.html)                                     | BCF-XML 3.0, BCF API 3.0, OpenCDE und der belegte Export ohne Import.                      |
| [IFC-Validierung](./OpenBIM-IFC-Validierung.html)             | buildingSMART Validation Service, lokale Prüfgrenzen und der Unterschied zu IDS.           |
| [bSDD](./OpenBIM-bSDD.html)                                   | Datenwörterbuch als Service, URI-Referenzen und die fehlende BauReady-Anbindung.           |
| [BauReady-Abgleich](./OpenBIM-BauReady-Abgleich.html)         | Belegte Fähigkeiten, bewusste Grenzen, echte Lücken und zulässige Aussagen.                |
| [Lücken und Roadmap](./OpenBIM-Luecken-und-Roadmap.html)      | Prioritäten, Arbeitspakete, Abnahmekriterien und was bewusst nicht gebaut wird.            |
| [Schweiz und ISO 19650](./OpenBIM-Schweiz-und-ISO-19650.html) | CDE-Anforderungen, Schweizer Praxisquellen, IDC und openbim.ch.                            |
| [Quellen](./OpenBIM-Quellen.html)                             | Normquellen, offizielle Seiten, PDFs und die Grenzen der Recherche.                        |
| [Veröffentlichung](./OpenBIM-Veroeffentlichung.html)          | Wie die Seiten als statische GitHub-Pages-Site veröffentlicht und gepflegt werden.         |

## Statuslegende

| Status               | Bedeutung                                                                                                     |
| -------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Belegt**           | Im Arbeitsbaum implementiert und mit einer nachvollziehbaren technischen Prüfung oder Dokumentation belegt.   |
| **Teilweise**        | Ein klarer Teil ist implementiert; der Rest ist ausdrücklich begrenzt oder nicht vorhanden.                   |
| **Offen**            | Keine Implementierung oder kein Nachweis im Arbeitsbaum.                                                      |
| **Bewusst begrenzt** | Produktentscheidung mit dokumentierter Sperre; keine versteckte Lücke, aber möglicherweise eine Projektlücke. |
| **Nicht geprüft**    | Es gibt keine Aussage, weil der Nachweis fehlt.                                                               |

## Grundsätze

1. **Normquelle vor Herstellerseite.** IDC und openbim.ch sind Schweizer Praxisquellen, keine Normierungsbehörden. buildingSMART und ISO liefern die normativen Grundlagen.
2. **Version vor Allgemeinplatz.** Jede Aussage nennt Standardversion, BauReady-Datei und Prüfgrenze.
3. **Keine Konformität ohne Beleg.** Ein grüner Test ist kein Zertifikat. Ein XSD-valides BCF-Paket ist kein BCF-API-Nachweis.
4. **Unsupported ist nicht bestanden.** Ein IDS-Checker, der einen nicht unterstützten Facet stillschweigend übergeht, ist gefährlicher als einer, der ihn ausdrücklich als «nicht geprüft» meldet.
5. **Keine privaten Modelle in der Wiki.** Beispiele und Tests bleiben synthetisch; echte Projektmodelle werden nur nach ausdrücklicher Freigabe und ausserhalb des Repositories geprüft.

## Pflege

- **Quelle der Wahrheit:** `wiki/openbim/` im Repository. Die GitHub-Pages-Seite ist eine veröffentlichte Kopie.
- **Überprüfung:** bei jeder Änderung an IFC-Worker, BCF-Export, Projektablage oder neuen Standardsversionen.
- **Mindestens:** Standardversion, Datum, BauReady-Beleg und offene Punkte nachführen.
- **Keine stillen Anpassungen:** Wenn eine Fähigkeit noch nicht belegt ist, bleibt der Status «offen» oder «nicht geprüft».

## Veröffentlichung

Die Dokumentation wird als statische Website über **GitHub Pages** veröffentlicht: <https://webjungle.github.io/BauReady-OpenBIM/>. Die Quelle bleibt `wiki/openbim/`; der BauReady-Anwendungscode bleibt privat. Der Weg, die Pflege und die Datengrenzen stehen auf [Veröffentlichung](./OpenBIM-Veroeffentlichung.html).
