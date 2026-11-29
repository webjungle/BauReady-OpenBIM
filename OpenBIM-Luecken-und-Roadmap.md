---
layout: default
---

<!-- openbim-source-hash: 3f04a33a2bb28f4a -->

[← Zur Übersicht](./)

# Lücken und Roadmap

Stand: **29.11.2026**<br>
Status: **Plan. IDS-Worker-Kern implementiert; Produktintegration, offizielle Testfälle und Abnahme offen. Keine Zeitschätzung, keine Freigabe.**<br>
Grundsatz: Erst den belegbaren Nutzen schliessen, dann den Standardumfang erweitern.

## 1. Priorisierung

| Priorität | Arbeitspaket                 | Nutzen                                                 | Aufwand | Abhängigkeit  |
| --------- | ---------------------------- | ------------------------------------------------------ | ------- | ------------- |
| **P0**    | Aussagen, Profil, Testmatrix | Verhindert falsche Konformitätsaussagen                | S       | —             |
| **P1**    | IDS 1.0 Checker              | Grösster fachlicher Hebel; macht Anforderungen prüfbar | L       | IFC-Basis     |
| **P2**    | IFC-Validierungsbericht      | Trennt Struktur- von Projektprüfung                    | M       | IFC-Basis     |
| **P3**    | BCF-Import/Round-Trip        | Schliesst die Koordinationsschleife                    | M       | BCF-Export    |
| **P4**    | bSDD read-only               | Erhält Bedeutungen und URIs                            | M       | IDS/IFC       |
| **P5**    | CDE-Metadaten/ISO 19650      | Macht die Ablage projektfähig                          | L       | Projektablage |
| **P6**    | IFC4.3-Alignment             | Öffnet Infrastruktur/Trassen                           | XL      | IFC-Worker    |
| **P7**    | BCF API/OpenCDE              | Echtzeit-Zusammenarbeit                                | L       | P3/P5         |
| **P8**    | Zertifizierung/MVD           | Formaler Nachweis                                      | X       | P1–P6         |

**S/M/L/XL** sind relative Grössen, keine Kalenderwochen. Die fachliche Abnahme bleibt bei Luca.

## 2. P0 — Aussagen und Profil sichern

### Ziel

BauReady soll nur Aussagen machen, die durch Code und Tests belegt sind.

### Ergebnisse

- diese Wiki mit Statuslegende,
- ein Claim-Register mit zulässigen/unzulässigen Sätzen,
- eine Testmatrix pro Standard,
- ein benannter Standards-Owner,
- ein Beschluss zum Zielprofil («Koordination» oder «CDE»).

### Abnahme

- Jede Aussage nennt Standardversion, BauReady-Beleg und Prüfgrenze.
- «Open-BIM-konform», «IFC-zertifiziert», «IDS-konform» und «BCF-API-konform» sind gesperrt, solange der Nachweis fehlt.
- Die Wiki ist im Repository versioniert und als statische GitHub-Pages-Site veröffentlicht.

### Nicht im Scope

- neue Softwarefunktionen,
- Zertifizierungsanträge,
- Aussagen zu realen Projektmodellen.

## 3. P1 — IDS 1.0 Checker

### Ziel

Externe `.ids`-Dateien gegen IFC-Modelle prüfen und nachvollziehbare Ergebnisse liefern.

**Detailplan:** [IDS-1.0-MVP](OpenBIM-IDS-MVP.md) mit Architektur, Testmatrix, Abnahmekriterien und ausdrücklichen Nicht-Zielen.

**Stand 29.11.2026:** Der Worker-Kern ist vorhanden: lokales XSD-Bundle, Parser, sechs Facets, fail-closed Status, CLI-Operation `IDS`, JSON-Bericht und 20 synthetische Python-Tests. Noch offen sind API, Queue, Datenbank, UI, offizielle buildingSMART-Testfälle, IFC2X3/IFC4X3-Fixtures, Vererbungs-/Typobjekt-/Materiallayer-Fälle, Performance und die fachliche Abnahme. Die Aussage «BauReady ist IDS-konform» bleibt gesperrt.

### Umfang

1. IDS-XML gegen das offizielle XSD auditieren.
2. Applicability und Requirements in eine interne Struktur übersetzen.
3. IFC-Entitäten, Property Sets, Base Names, Werte, Klassifikationen und Materialien auswerten.
4. Vererbung, Typobjekte und IFC-Versionsunterschiede berücksichtigen.
5. Ergebnis pro Specification und Objekt: `PASS`, `FAIL`, `NOT_APPLICABLE`, `UNSUPPORTED`.
6. JSON-Bericht mit IDS-Hash, IFC-Hash, Engine-Version und Begründung.
7. Optional BCF-XML-3.0-Topics für FAIL-Fälle.
8. Keine stillen «Pass»-Ergebnisse für nicht unterstützte Facets.

### Abnahme

- Repräsentative Teilmenge der offiziellen IDS-Testsuite.
- Synthetische IFC2X3/IFC4/IFC4.3-Fixtures.
- Required/optional/prohibited, fehlende Property, falscher Wert, Klassifikation, Material, Vererbung, Typobjekt.
- Negativtest: unbekannter Facet → `UNSUPPORTED`, nicht `PASS`.
- Determinismus: gleiche Eingabe + gleiche Engine = gleicher Bericht/Hash.
- Kein privates Modell im Repository.

### Risiken

- Property-Vererbung und Typobjekte werden falsch interpretiert.
- IFC2X3/IFC4/IFC4.3 unterscheiden sich bei Klassifikation und Material.
- IDS 1.1/2.0 verändern Details; zunächst nur 1.0 unterstützen.

## 4. P2 — IFC-Validierungsbericht

### Ziel

Die lokale IFC-Prüfung transparenter machen und von einer vollständigen normativen Validierung unterscheiden.

### Umfang

- Prüfarten trennen: Syntax, Schema, normative Regeln, Industry Practices, projektspezifische Regeln.
- Open-Source-Validator lokal betreiben, wenn möglich.
- Opt-in-Upload zum buildingSMART-Dienst, nie automatisch.
- Bericht mit Datei-Hash, Validator-Version, Datum und Prüfumfang.
- Nicht geprüfte Prüfarten ausdrücklich als «nicht geprüft» ausweisen.

### Abnahme

- Bekannte gute und schlechte IFC-Fixtures werden korrekt unterschieden.
- Ein nicht durchgeführter Test erscheint nicht als «bestanden».
- Private Modelle werden ohne Opt-in nicht hochgeladen.
- Der Bericht ist reproduzierbar und archivierbar.

## 5. P3 — BCF-Import und Round-Trip

### Ziel

BCF-Pakete aus Fremdsystemen lesen und mit BauReady-Findings verbinden.

### Umfang

- BCF-XML 3.0 importieren: `bcf.version`, `project.bcfp`, `extensions.xml`, `markup.bcf`, `.bcfv`, PNG.
- Topics, Kommentare, Status, Typ, Viewpoints und Snapshots erhalten.
- GUIDs stabil halten.
- Unbekannte Extensions nicht verwerfen.
- Importierte Topics einem Projekt/Lauf zuordnen, ohne bestehende Bewertungen zu überschreiben.

### Abnahme

- Export → Import → Export erhält GUIDs, Status und Kommentare.
- Import eines Fremd-BCF von Solibri/BIMcollab/Revit durch Luca.
- Keine Datenverluste bei unbekannten Feldern.
- Keine IFC-Bytes im BCF.

## 6. P4 — bSDD read-only

### Ziel

Bedeutungen von Klassen, Eigenschaften und Materialien anzeigen und URIs erhalten.

### Umfang

- bSDD-URI auflösen und cachen.
- Dictionary, Class, Property und Material anzeigen.
- `IfcClassification`/`IfcClassificationReference` beim IFC-Import/Export erhalten.
- IDS-`uri`-Felder berücksichtigen.
- Offline-Cache mit Stand und Ablauf.
- Unbekannte URI = Warnung.

### Abnahme

- Bekannte bSDD-URIs werden korrekt angezeigt.
- IFC-Round-Trip erhält Klassifikations-URIs.
- IDS-Check mit `uri` verwendet die Referenz.
- Keine projektbezogenen Daten an bSDD.

### Nicht im Scope

- bSDD-Authoring,
- bSDD-Hosting,
- automatische Übernahme unbekannter Definitionen.

## 7. P5 — CDE-Metadaten und ISO 19650

### Ziel

Die Projektablage um die Mindestmetadaten eines CDE erweitern, ohne eine vollständige ISO-19650-Prozessberatung zu versprechen.

### Umfang

- eindeutige Container-ID nach dokumentierter Konvention,
- Status/Suitability,
- Revision,
- Klassifikation nach vereinbartem System und Version,
- Zustandswechsel (WIP/Shared/Published/Archived),
- Benutzer und Zeitpunkt pro Übergang,
- Zugriffskontrolle pro Container,
- Audit append-only.

### Abnahme

- Zustandsautomat mit erlaubten/verbotenen Übergängen.
- Rollen- und Rechteprüfung.
- Konfigurierbare Statuscodes; keine hartcodierten UK-Codes.
- Bestehende Revisionen und Hashes bleiben unverändert.
- Keine Vermischung mit IFC-Koordinationsläufen.

### Wichtig

ISO 19650 verlangt **Status/Suitability**, aber nicht universell die UK-Codes `S0`–`S7`, `A1`, `B1`, `CR`. Diese Codes stammen aus einem nationalen Anhang. Für Schweizer Projekte müssen die Codes mit EIR/BEP/Vertrag vereinbart werden.

## 8. P6 — IFC4.3-Alignment/LinearPlacement

### Ziel

Trassen, Achsen und lineare Platzierungen für Infrastrukturmodelle verarbeiten.

### Umfang

- `IfcAlignment`, `IfcLinearPlacement`, `IfcGridPlacement` erkennen.
- Placements kontrolliert auflösen; keine falsche Geometrie.
- Units, CRS und Höhenbezug berücksichtigen.
- Nicht unterstützte Fälle weiterhin klar blockieren.

### Abnahme

- Synthetische Achsenmodelle mit geraden, gekrümmten und überhöhten Abschnitten.
- Ein freigegebenes reales Testmodell ausserhalb des Repositories.
- Keine stillen Näherungen; Abweichungen werden sichtbar.
- Bestehende lokale Placements bleiben unverändert.

### Warum zuletzt?

Alignment ist fachlich anspruchsvoll und ohne reales Testmodell nicht seriös abnehmbar. Es ist trotzdem der grösste Infrastruktur-Hebel.

## 9. P7 — BCF API/OpenCDE

### Ziel

Echtzeit-Zusammenarbeit mit Fremdsystemen, falls der Markt sie verlangt.

### Umfang

- OpenCDE Foundation API,
- BCF API 3.0,
- Authentifizierung und Berechtigungen,
- Projekte, Topics, Kommentare, Viewpoints, Dokumente, Events,
- Pagination und Fehlerfälle.

### Abnahme

- Zwei Clients gleichzeitig.
- Fremdsystem-Integration.
- Reconnect und Konfliktfälle.
- Keine Rechteausweitung durch Gast- oder API-Sitzungen.

### Nicht im Scope

- eine eigene Kollaborationsplattform,
- E-Mail-/Chat-Ersatz,
- beliebige OpenCDE-APIs ausser BCF.

## 10. P8 — Zertifizierung/MVD

### Ziel

Formalen Nachweis prüfen, falls Ausschreibung oder Markt ihn verlangen.

### Umfang

- buildingSMART-Softwarezertifizierung,
- MVD-Zertifizierung (z. B. IFC4 Reference View),
- externe Auditierung.

### Abnahme

- Zertifizierungsentscheid von buildingSMART,
- dokumentierter Prüfumfang,
- keine Selbstauskunft als Zertifikat.

### Einordnung

Zertifizierung ist **kein Entwicklungs-Feature**. Sie ist ein organisatorischer Prozess mit Kosten, Wartung und jährlicher Überprüfung. Ohne konkreten Bedarf nicht starten.

## 11. Minimum für ein «OpenBIM-Koordinationsprofil»

Ein ehrliches Minimum wäre:

- **P0** Aussagen/Profil,
- **P1** IDS 1.0 Checker,
- **P2** IFC-Validierungsbericht,
- **P3** BCF-Import/Round-Trip.

Damit könnte BauReady sagen:

> «BauReady prüft IFC-Modelle gegen IDS 1.0, validiert die IFC-Struktur lokal und tauscht BCF-XML-3.0-Issues in beide Richtungen aus.»

Das wäre **kein** vollständiges Open-BIM-Produkt, aber ein belegbares Koordinationsprofil. bSDD, CDE und IFC4.3-Alignment bleiben danach separat.

## 12. Was bewusst nicht gebaut wird

- **Kein eigener IFC-Validator** von Grund auf; lieber den offiziellen Open-Source-Validator nutzen.
- **Kein bSDD-Authoring/Hosting.**
- **Keine vollständige CDE-Prozessberatung.**
- **Keine IFC4.3-Alignment-Näherung** ohne reales Testmodell.
- **Keine BCF-API-Demo** ohne Rechte- und CDE-Konzept.
- **Keine Zertifizierung** ohne konkreten Marktbedarf.

## 13. Testmatrix

| Bereich | Fixtures                                                                                             | Abnahme                                                                    |
| ------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| IDS     | IFC2X3/4/4.3; required/optional/prohibited; Property, Klassifikation, Material; Vererbung; Typobjekt | Offizielle Testfälle + synthetische Negativtests; `UNSUPPORTED` nie `PASS` |
| IFC     | gute/schlechte Syntax; Schemafehler; EXPRESS-Regel; grosse Koordinaten; lokale Placements            | Lokale Prüfung + Vergleich mit offiziellem Dienst                          |
| BCF     | Export/Import; Kommentare; Viewpoints; Status; unbekannte Extensions                                 | XSD + Round-Trip + Fremdsystem                                             |
| bSDD    | bekannte/unbekannte URI; offline; IFC-Round-Trip                                                     | URI-Erhaltung + Warnung bei unbekannt                                      |
| CDE     | Statusübergänge; Rollen; Revision; Klassifikation; Audit                                             | Zustandsautomat + Rechte + Unveränderlichkeit                              |
| IFC4.3  | Achsen, Krümmung, Überhöhung, Grid/Linear                                                            | Synthetisch + reales Testmodell                                            |

## 14. Governance

- **Standards-Register:** Version, Quelle, Datum, Gültigkeit.
- **Claim-Review:** Bei jedem Release prüfen, ob die Wiki-Aussagen noch stimmen.
- **Engine-Pinning:** IfcOpenShell- und Validator-Version im Bericht.
- **Keine stillen Updates:** Standardwechsel erzeugen einen neuen Wiki-Stand.
- **Trennung:** Plan, Implementierung, technische Prüfung, Veröffentlichung und fachliche Abnahme bleiben getrennt.

## 15. Offene Entscheidungen

1. Koordinationsprofil oder CDE als Produktkern?
2. IDS nur prüfen oder auch authorieren?
3. BCF-API jetzt oder erst nach CDE-Metadaten?
4. IFC4.3-Alignment als Muss für SBB/Infrastruktur?
5. Welche Statuscodes gelten in Schweizer Projekten?
6. Wer ist Standards-Owner und wer gibt Konformitätsaussagen frei?

Ohne diese Entscheide bleibt die Roadmap eine Optionenliste.
