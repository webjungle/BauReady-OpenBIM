---
layout: default
---

<!-- openbim-source-hash: 3f04a33a2bb28f4a -->

[← Zur Übersicht](./)

# BauReady-Abgleich

Stand: **29.11.2026**<br>
Zweck: Belegter Ist-Stand, bewusste Grenzen und echte Lücken in einer Tabelle. Keine Konformitätserklärung.

## 1. Ergebnis in einem Satz

BauReady deckt **IFC-Verarbeitung, BCF-XML-Export und einen IDS-1.0-Worker-Kern in einer belegten Teilmenge** ab; **API/UI/Queue für IDS, bSDD, BCF-API, der offizielle IFC-Validator, MVD und eine vollständige ISO-19650-CDE fehlen**. Damit ist BauReady **nicht als Ganzes Open-BIM-konform**.

## 2. Evidenzmatrix

| Fähigkeit                   | Status                       | Beleg im Arbeitsbaum                                                                                               | Konsequenz                                                                                                 |
| --------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| **IFC lesen**               | **Teilweise**                | `SUPPORTED_CHECK_SCHEMAS` in `apps/ifc_worker/bauready_ifc/engine.py`; `clash-checks.md`; `studies-and-library.md` | IFC2X3/IFC4/IFC4X1/IFC4X2/IFC4X3-Varianten für Vorschau/Kollision; keine Aussage über alle IFC-Funktionen. |
| **IFC schreiben**           | **Teilweise**                | `SUPPORTED_SCHEMAS`; `generator.py`; `architecture.md`                                                             | IFC2X3/IFC4/IFC4X3_ADD2 mit lokalen Placements; keine Schema-Migration.                                    |
| **IFC4.3-Infrastruktur**    | **Bewusst begrenzt**         | `capability-matrix.json`: Grid/Linear/Alignment blockiert                                                          | Für Trassen/Achsen heute nicht ausreichend; kein Alignment-View.                                           |
| **IDS 1.0**                 | **Teilweise (Worker-Kern)**  | `bauready_ifc/ids`: XSD-Audit, sechs Facets, fail-closed Status, JSON; synthetische Tests; CLI `IDS`                | Noch kein Produktpfad über API/Queue/DB/UI und keine fachliche Abnahme.                                  |
| **BCF-XML 3.0 Export**      | **Teilweise**                | `bcf.py`: `VersionId="3.0"`, XSD-Validierung, Topics/Kommentare/Viewpoints/Snapshots                               | Dateiaustausch möglich; kein Rückkanal.                                                                    |
| **BCF-Import**              | **Offen**                    | Kein Importpfad                                                                                                    | Fremd-BCF kann nicht zurückgelesen werden.                                                                 |
| **BCF API 3.0 / OpenCDE**   | **Offen**                    | Keine API-Endpunkte, keine Foundation API                                                                          | Keine Echtzeit-Zusammenarbeit mit Fremdsystemen.                                                           |
| **IFC-Validierung**         | **Teilweise**                | `_validate_schema` mit `express_rules=False`; lokale Ausgabeprüfung                                                | Syntax/Schema-Grundprüfung, nicht der offizielle normative Umfang.                                         |
| **bSDD**                    | **Offen**                    | Keine Treffer für `bSDD`, `IfcClassification`, `ClassificationReference`                                           | Keine URI-Auflösung, keine Klassifikationserhaltung.                                                       |
| **ISO 19650 CDE**           | **Teilweise, nicht konform** | Projektablage, Revisionen, Rechte, Gastzugänge, Audit in `studies-and-library.md`                                  | Status/Suitability, Klassifikation und formale Zustandswechsel fehlen.                                     |
| **ISO 7817-1 / LOIN**       | **Offen**                    | Keine LOIN-Modellierung                                                                                            | IDS könnte alphanumerische Teile abdecken; kein LOIN-Produkt.                                              |
| **ISO 29481 / IDM**         | **Offen**                    | Keine IDM-/Exchange-Requirement-Modellierung                                                                       | Keine formale Verbindung von Prozess und IDS.                                                              |
| **MVD / Zertifizierung**    | **Nicht belegt**             | Keine buildingSMART-Zertifizierung                                                                                 | Keine Aussage zu IFC4 Reference View oder Alignment View.                                                  |
| **Schweizer Praxisquellen** | **Eingeordnet**              | IDC-PDF V1.1; openbim.ch/über uns                                                                                  | Praxisleitfaden, keine Norm; keine Konformitätsaussage daraus.                                             |

## 3. Was BauReady heute sagen darf

| Zulässige Aussage                                                         | Bedingung                                                      |
| ------------------------------------------------------------------------- | -------------------------------------------------------------- |
| «BauReady liest IFC2X3, IFC4 und IFC4.3 für Vorschau und Kollision.»      | Mit dem Zusatz «mit dokumentierten Sperren».                   |
| «BauReady exportiert BCF-XML-3.0-Pakete.»                                 | Mit dem Zusatz «XSD-validiert; kein BCF-Import/keine BCF-API». |
| «BauReady prüft die eigene IFC-Ausgabedatei lokal auf Syntax und Schema.» | Nicht als vollständige IFC-Validierung bezeichnen.             |
| «BauReady verwaltet Projektdateien, Revisionen, Rechte und Audit.»        | Nicht als ISO-19650-CDE bezeichnen.                            |
| «BauReady hat eine dokumentierte IFC-4.3-Teilmenge.»                      | Nicht als «IFC4.3 vollständig» bezeichnen.                     |

## 4. Was BauReady heute nicht sagen darf

| Unzulässige Aussage                        | Grund                                                            |
| ------------------------------------------ | ---------------------------------------------------------------- |
| «BauReady ist Open-BIM-konform.»           | IDS nur als Worker-Kern; keine bSDD-, BCF-API-, CDE- oder Zertifizierungsabdeckung. |
| «BauReady ist IFC-zertifiziert.»           | Keine buildingSMART-Zertifizierung.                              |
| «BauReady unterstützt IFC4.3 vollständig.» | Alignment/LinearPlacement/GridPlacement blockiert.               |
| «BauReady ist IDS-konform.»                | Kein Produktpfad, keine offiziellen Testfälle, keine Abnahme; ein Worker-Kern allein ist keine Konformität. |
| «BauReady ist BCF-3.0-konform.»            | Ohne Qualifier falsch; nur XML-Export ist teilweise belegt.      |
| «BauReady ist BCF-API-konform.»            | Keine API.                                                       |
| «BauReady ist bSDD-konform.»               | Keine bSDD-Anbindung.                                            |
| «BauReady ist ein ISO-19650-CDE.»          | CDE-Mindestmerkmale nicht vollständig.                           |
| «Der FDK-Katalog ist bSDD.»                | FDK ist ein interner Katalog.                                    |

## 5. Bewusste Grenzen und echte Lücken

| Kategorie               | Beispiele                                                                                                                | Bewertung                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| **Bewusste Begrenzung** | Grid-/Linear-/Alignment-Placements, Spiegelung, Tilt, unbekannte Skalierung, ungeklärte CRS, grosse absolute Koordinaten | Kein Standardverstoss, aber eine Projektlücke, wenn diese Fälle gefordert sind. |
| **Teilfähigkeit**       | IFC lesen/schreiben, BCF-XML-Export, lokale IFC-Schema-Prüfung, Projektablage                                            | Belegt, aber nicht vollständig.                                                 |
| **Echte Lücke**         | IDS-Produktpfad, bSDD, BCF-Import/API, offizieller Validator, CDE-Metadaten, LOIN/IDM                                     | Für viele openBIM-Aufgaben erforderlich; heute nicht oder nur als Worker-Kern vorhanden. |
| **Nicht belegt**        | MVD-Zertifizierung, externe BCF-Abnahme, reale IFC4.3-Alignment-Modelle                                                  | Es gibt keine Aussage, weil der Nachweis fehlt.                                 |

## 6. Auswirkung auf Ausschreibungen

### Beispiel 1: «IFC-Modelle koordinieren»

BauReady kann einen Teil abdecken: Modelle lesen, Kollisionen prüfen, BCF-XML exportieren. **Nicht** abgedeckt: BCF-Import, BCF-API, IDS-Produktpfad, IFC4.3-Alignment.

### Beispiel 2: «IDS-Anforderungen prüfen»

BauReady hat dafür einen **IDS-1.0-Worker-Kern** (XSD-Audit, sechs Facets, fail-closed JSON). Es fehlen aber noch Upload, Queue, API, UI und die fachliche Abnahme; eine IFC-Kollisionsprüfung ist kein IDS-Check.

### Beispiel 3: «Open-BIM-Daten liefern»

BauReady kann IFC lesen/schreiben und BCF exportieren. Die Lieferung ist aber nur so gut wie die vereinbarte IFC-Version, MVD, IDS und Klassifikation. Ohne diese Projektangaben ist «openBIM» nicht prüfbar.

### Beispiel 4: «ISO-19650-CDE»

BauReady hat eine Projektablage mit Revisionen, Rechten und Audit. Das ist eine gute Basis, aber **kein vollständiges CDE**: Status/Suitability, Klassifikation, formale Zustandswechsel und die dazugehörigen Metadaten fehlen.

## 7. Offene Nachweise

Diese Punkte sind ausdrücklich **nicht** erbracht:

- BCF-Import in Solibri, BIMcollab oder Revit.
- BCF-Export-Abnahme durch ein Fremdsystem.
- IDS-Check gegen offizielle Testfälle.
- Vergleich der lokalen IFC-Prüfung mit dem buildingSMART Validation Service.
- IFC4.3-Alignment-/LinearPlacement-Modell.
- CDE-Zustandsautomat mit Status/Suitability und Klassifikation.
- MVD-/buildingSMART-Zertifizierung.
- Reale Projektmodelle (nur synthetische Fixtures).

## 8. Fazit

BauReady ist **kein «Open-BIM-Produkt» mit vollständiger Standardabdeckung**. Es ist ein Bauwerkzeug mit einer soliden IFC-/BCF-Basis und klaren, dokumentierten Grenzen. Der ehrliche nächste Schritt ist nicht eine breitere Marketingaussage, sondern die Schliessung der belegbaren Lücken: **IDS zuerst**, dann **Validierungsbericht**, dann **BCF-Rückkanal**, dann **bSDD** und **CDE-Metadaten**.

Die Details und Abnahmekriterien stehen auf [Lücken und Roadmap](OpenBIM-Luecken-und-Roadmap.md).
