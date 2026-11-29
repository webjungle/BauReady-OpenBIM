---
layout: default
---

<!-- openbim-source-hash: 3f04a33a2bb28f4a -->

[← Zur Übersicht](./)

# Quellen

Stand der Recherche: **29.11.2026**<br>
Zweck: Nachvollziehbare Quellen für die Wiki. Keine Quelle wird als Zertifizierung oder Freigabe interpretiert.

## 1. Normen und offizielle Standards

| Quelle                                                                                                                                                       | Verwendung                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| buildingSMART, **Information Delivery Specification (IDS)**: <https://www.buildingsmart.org/standards/bsi-standards/information-delivery-specification-ids/> | IDS 1.0, offizieller Standard seit 01.06.2024; Abgrenzung zu IDS-Audit; Grenze auf alphanumerische Informationen. |
| buildingSMART, **IDS-Softwareimplementierungen**: <https://technical.buildingsmart.org/ids-software-implementations/>                                        | Liste ist anbietergepflegt, nicht geprüft und keine Zertifizierungsliste.                                         |
| buildingSMART, **BIM Collaboration Format (BCF)**: <https://www.buildingsmart.org/standards/bsi-standards/bim-collaboration-format/>                         | BCF 3.0, XML vs. API, 1000-Komponenten-Grenze, Dateistruktur.                                                     |
| buildingSMART, **BCF-API**: <https://github.com/buildingSMART/BCF-API>                                                                                       | REST-/JSON-API 3.0, OpenCDE Foundation API, Endpunkte und Ressourcen.                                             |
| buildingSMART, **IFC Validation Service**: <https://www.buildingsmart.org/users/services/validation-service/>                                                | Prüfumfang (STEP, Schema, normative Regeln), 250-MB-Grenze, keine Projektregeln, keine Zertifizierung.            |
| buildingSMART, **bSDD**: <https://www.buildingsmart.org/users/services/buildingsmart-data-dictionary/>                                                       | bSDD ist ein Service, kein Standard; Definitionen, keine Projekt-/Produktdaten; ISO 12006-3/23386/23387.          |
| buildingSMART, **bSDD-Referenzierung in IFC/IDS**: <https://technical.buildingsmart.org/services/bsdd/referencing-bsdd-in-ids-and-ifc/>                      | URI-Mapping zwischen bSDD, IFC und IDS.                                                                           |
| buildingSMART, **Industry Foundation Classes**: <https://www.buildingsmart.org/standards/bsi-standards/industry-foundation-classes>                          | IFC 4.3.2.0, ISO 16739, ältere Versionen.                                                                         |
| ISO, **ISO 16739-1:2024**: <https://www.iso.org/standard/84123.html>                                                                                         | IFC-Datenschema, Edition 2, 2024.                                                                                 |
| ISO, **ISO 19650-1:2018**: <https://www.iso.org/standard/68078.html>                                                                                         | Informationsmanagement, Konzepte und Prinzipien.                                                                  |
| ISO, **ISO 19650-2:2018**: <https://www.iso.org/standard/68080.html>                                                                                         | Delivery Phase, CDE-Anforderungen.                                                                                |
| ISO, **ISO 7817-1:2024**: <https://www.iso.org/standard/82914.html>                                                                                          | Level of Information Need; ersetzt EN 17412-1:2020.                                                               |
| ISO, **BIM-Übersicht**: <https://www.iso.org/sectors/building-construction/building-information-modelling>                                                   | Einordnung von ISO 19650, ISO 16739, ISO 7817 und weiteren BIM-Normen.                                            |

## 2. Schweizer Praxisquellen

| Quelle                                                                                                                                                      | Verwendung                                                                                                                |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| IDC, **BIM-Modellierungsempfehlung für ArchiCAD V1.1** (PDF): <https://www.idc.ch/fileadmin/user_upload/Daten/pdf/bim/BIM_Modellierungsempfehlung_v1.1.pdf> | Praxisempfehlung für ArchiCAD, 2024; strukturierter Modellaufbau, Klassifikation, Eigenschaften, IFC-Mapping. Keine Norm. |
| IDC, **Open BIM Standards**: <https://www.idc.ch/bim/open-bim/open-bim-standards>                                                                           | Hersteller-/Distributor-Übersichtsseite. Keine Normquelle.                                                                |
| IDC, **Warum Open BIM**: <https://www.idc.ch/bim/open-bim/warum-open-bim>                                                                                   | Praktische Argumentation eines Herstellers. Keine Normquelle.                                                             |
| IDC, **BIM-Workflow**: <https://www.idc.ch/bim/open-bim/bim-workflow>                                                                                       | Praxis-Workflow eines Herstellers. Keine Normquelle.                                                                      |
| openbim.ch, **Über uns**: <https://openbim.ch/ueber-uns/>                                                                                                   | Verband Schweizer BIM-Softwarelieferanten; keine Normierungsbehörde.                                                      |

## 3. CDE- und Statuscode-Hinweise

| Quelle                                                                                                                                                                                                                       | Verwendung                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| UK BIM Framework, **Guidance Part C: Facilitating the CDE**: <https://ukbimframework.org/wp-content/uploads/2020/09/Guidance-Part-C_Facilitating-the-common-data-environment-workflow-and-technical-solutions_Edition-1.pdf> | CDE-Metadaten, Statuscodes und Übergänge; UK-National- Annex-Kontext. |
| UK BIM Framework, **Guidance Part 2: Processes for Project Delivery**: <https://ukbimframework.org/wp-content/uploads/2020/04/ISO19650GuidancePart4.pdf>                                                                     | Statuscodes `S0`–`S7`, `A1`, `B1`, `CR` als britisches Beispiel.      |

**Wichtig:** Die UK-Codes sind ein nationaler Anhang, kein universeller ISO-19650-Standard. Für Schweizer Projekte müssen Statuscodes und Klassifikation projektbezogen vereinbart werden.

## 4. BauReady-Code und -Dokumentation

| Pfad                                           | Verwendung                                                                 |
| ---------------------------------------------- | -------------------------------------------------------------------------- |
| `apps/ifc_worker/bauready_ifc/engine.py`       | IFC-Schemata, Analyse, lokale Validierung, Ausgabeprüfung.                 |
| `apps/ifc_worker/bauready_ifc/bcf.py`          | BCF-XML-3.0-Export, XSD-Validierung, Topics/Viewpoints/Snapshots.          |
| `apps/ifc_worker/bauready_ifc/ids/spec.py`     | IDS-1.0-XSD-Audit, Parser, Restrictions und Cardinality.                    |
| `apps/ifc_worker/bauready_ifc/ids/evaluate.py` | Sechs IDS-Facets, PartOf-Rekursion und deterministischer JSON-Bericht.     |
| `apps/ifc_worker/bauready_ifc/ids/schemas/`    | Offizielle IDS-1.0-XSD und W3C-Importe; Quelle und Hashes in `SOURCE.md`.   |
| `apps/ifc_worker/requirements.lock`            | IfcOpenShell 0.8.5, lxml, cadquery-ocp und weitere Laufzeitabhängigkeiten. |
| `docs/ifc-coordination/capability-matrix.json` | Unterstützte und blockierte Platzierungsfälle.                             |
| `docs/ifc-coordination/architecture.md`        | IFC-Transformationsmodell, Validierungsgrenzen, Sicherheitsgrenzen.        |
| `docs/ifc-coordination/clash-checks.md`        | BCF-Export, Prüfumfang, synthetische Tests, Grenzen.                       |
| `docs/ifc-coordination/studies-and-library.md` | Projektablage, Revisionen, Rechte, Gastzugänge, Audit.                     |
| `docs/ifc-coordination/verification.md`        | Historischer IFC-Prüflauf; keine aktuelle Abnahme.                         |

## 5. Recherchegrenzen

- **ISO-Volltexte nicht gelesen.** Die ISO-Normen sind kostenpflichtig. Die Einordnung stützt sich auf offizielle Abstracts, ISO-Katalogeinträge, nationale Anhänge und öffentliche Guidance. Für eine vertragliche oder zertifizierungsrelevante Aussage müssen die Volltexte beschafft und fachlich geprüft werden.
- **IDC-Seiten sind JavaScript-/Navigationslastig.** Die Seiten `open-bim-standards`, `warum-open-bim` und `bim-workflow` lieferten beim Abruf überwiegend Navigation. Verwendet wurde die PDF-Modellierungsempfehlung sowie die Über-seiten von IDC/openbim.ch.
- **Keine privaten Modelle.** Es wurden keine echten Projektmodelle gelesen, kopiert oder getestet.
- **Synthetische IDS-Tests.** Für den IDS-Worker-Kern wurden am 29.11.2026 gezielte Python-Tests mit synthetischen IFC4/IDS-Fixtures ausgeführt. Es wurden keine Builds, Browserabläufe oder nativen Abnahmen ausgeführt. Die bestehenden Nachweise in `docs/ifc-coordination/` bleiben datiert und werden hier nur eingeordnet.
- **Veröffentlichung als statische Seite.** Die Dokumentation wird über GitHub Pages veröffentlicht; das GitHub-Wiki wird nicht verwendet.

## 6. Pflege der Quellen

- Jede Quelle nennt Titel, URL und Abrufdatum.
- Normversionen werden bei Änderungen neu geprüft.
- Hersteller- und Verbandsquellen werden als solche gekennzeichnet.
- Ein toter Link wird nicht durch eine ähnliche Aussage ersetzt, sondern als offen markiert.
- Neue Standards (z. B. IDS 1.1/2.0) erhalten eine eigene Statuszeile, keine stillschweigende Übernahme.
