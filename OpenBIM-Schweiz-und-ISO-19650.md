---
layout: default
---

<!-- openbim-source-hash: 27c91686a275a53a -->

[← Zur Übersicht](./)

# Schweiz und ISO 19650

Stand: **29.11.2026**<br>
Zweck: ISO-19650-CDE-Anforderungen, Schweizer Praxisquellen und die BauReady-Lücke sauber trennen.

## 1. Warum die Schweizer Einordnung wichtig ist

Open BIM ist international genormt, aber Projekte werden national und vertraglich umgesetzt. In der Schweiz kommen insbesondere zusammen:

- **ISO 19650** für Informationsmanagement und CDE,
- **buildingSMART** für IFC, IDS und BCF,
- **nationale/projektbezogene** EIR, BEP, Klassifikationen und Statuscodes,
- **Hersteller- und Verbandsempfehlungen** wie IDC und openbim.ch.

Diese Ebenen dürfen nicht vermischt werden. Eine Herstellerempfehlung ist keine Norm; ein Verband ist keine Normierungsbehörde.

## 2. ISO 19650: Was ein CDE mindestens können muss

Nach ISO 19650-2 (Delivery Phase) muss das CDE unter anderem ermöglichen:

1. **Eindeutige ID** jedes Information Containers nach einer vereinbarten, dokumentierten Konvention mit Feldern und Trennzeichen.
2. **Codierte Feldwerte** aus einem vereinbarten Codierungsstandard.
3. **Metadaten:** Status (Suitability), Revision und Klassifikation nach einem Framework (ISO 12006-2).
4. **Zustandswechsel** zwischen WIP, Shared, Published und Archived.
5. **Audit:** Benutzer und Datum jedes Übergangs.
6. **Zugriffskontrolle** auf Container-Ebene.

Das ist die technische Mindestbasis. Ein Tool, das nur Dateien versioniert, ist noch kein CDE.

## 3. Statuscodes: ISO ja, UK-Codes nein

ISO 19650 verlangt **einen Status/Suitability**, aber nicht universell die britischen Codes. Die häufig zitierten Codes:

- `S0`–`S7` für Work in Progress/Shared,
- `A1`, `A2`, … für autorisierte/akzeptierte Informationen,
- `B1`, `B2`, … für partielle Freigaben,
- `CR` für As-Constructed Records

stammen aus einem **nationalen Anhang** (UK). Sie sind ein verbreitetes Beispiel, aber **kein automatischer Schweizer Standard**.

Für Schweizer Projekte gilt:

- Die Statuscodes werden mit EIR/BEP/Vertrag vereinbart.
- Ein Tool muss die Code-Liste **konfigurierbar** halten.
- Die Bedeutung eines Codes muss dokumentiert sein.
- Ein Statuswechsel ist ein auditierbarer Prozess, kein Dropdown ohne Regeln.

## 4. BauReady-Stand

### 4.1 Vorhanden

- Projektablage mit Ordnern und Unterordnern,
- feste Dateirevisionen und SHA-256-Hashes,
- Archivierung und endgültige Löschung mit Verwendungsprüfung,
- Rollen, Projektmitgliedschaften und Gastzugänge,
- Kommentare, Freigaben und Audit-Ereignisse,
- kontrollierte Downloads und Gastansichten.

Beleg: `docs/ifc-coordination/studies-and-library.md`.

### 4.2 Nicht vorhanden

| CDE-Merkmal                                   | BauReady heute                                                                      |
| --------------------------------------------- | ----------------------------------------------------------------------------------- |
| Eindeutige Container-ID nach Konvention       | Datei-/Revisions-IDs vorhanden; keine dokumentierte Container-ID-Konvention.        |
| Status/Suitability                            | Kein Statusfeld mit definierter Semantik.                                           |
| Revision                                      | Vorhanden (feste Revisionen).                                                       |
| Klassifikation nach ISO 12006-2               | Kein Klassifikationsfeld; FDK-/AKS-/eBKP-Mapping ist geplant, nicht CDE-Metadatum.  |
| Zustandswechsel WIP/Shared/Published/Archived | Kein formaler Zustandsautomat.                                                      |
| Audit pro Übergang                            | Audit-Ereignisse vorhanden, aber nicht als CDE-Zustandsprotokoll modelliert.        |
| Zugriff pro Container                         | Projekt-/Rollen-/Gastzugriff vorhanden; keine containerbezogene Statusabhängigkeit. |

**Fazit:** BauReady hat eine gute Ablagebasis, ist aber **kein vollständiges ISO-19650-CDE**.

## 5. LOIN und IDM

### ISO 7817-1 / LOIN

Die LOIN-Norm (Level of Information Need) beschreibt, **welche Informationen** für welchen Zweck und welche Phase benötigt werden. Sie umfasst mehr als eine Property-Liste:

- geometrische Detaillierung,
- alphanumerische Informationen,
- Dokumentation,
- Zweck und Nutzung.

IDS kann einen Teil davon abbilden, nämlich die alphanumerischen Anforderungen. IDS ist **kein vollständiges LOIN-Werkzeug**. BauReady hat heute keine LOIN-Modellierung.

### ISO 29481 / IDM

IDM (Information Delivery Manual) beschreibt den Informationslieferungsprozess und die Austauschanforderungen. Es verbindet Projektprozess und technische Spezifikation. BauReady hat keine IDM-/Exchange-Requirement-Modellierung. Eine IDS-Datei kann aus einem IDM abgeleitet werden, ersetzt es aber nicht.

## 6. IDC: Herstellerempfehlung, keine Norm

IDC ist ein Schweizer Distributor für ArchiCAD, Solibri, BIMcloud und BIMx. Die «BIM-Modellierungsempfehlung für ArchiCAD» V1.1 (2024) ist eine **Praxisanleitung für ArchiCAD**, keine Norm.

Inhaltlich empfiehlt sie unter anderem:

- einen strukturierten Modellaufbau,
- Klassifikation und Eigenschaften für Informations- und Mengenauswertung,
- konsistente IFC-Typen und PredefinedTypes,
- Öffnungen mit dem Öffnungswerkzeug,
- Bauteilaufbau, der zu IFC und Mengen passt,
- offene Schnittstellen wie IFC, SAF und BCF.

Das ist wertvoll für Modellierungsqualität und Test-Fixtures. Es ist **keine** allgemeine openBIM-Konformitätsvorgabe. Die Empfehlung ist explizit für ArchiCAD und konsolidiert Anforderungen aus verschiedenen BIM-Workflows.

## 7. openbim.ch: Verband, keine Normierungsbehörde

openbim.ch ist der **Verband Schweizer BIM-Softwarelieferanten**. Der Verband:

- fördert open BIM in der Schweiz,
- vernetzt Anbieter, Schulen, Institutionen und Behörden,
- wirkt in BIM-Gremien mit,
- organisiert Fachveranstaltungen,
- pflegt Beziehungen zu Politik und Branchenverbänden.

Der Verband ist **keine Normierungsbehörde**. Seine Aussagen sind Praxis- und Branchenpositionen, keine ISO- oder buildingSMART-Normen.

## 8. Was das für BauReady bedeutet

1. **Nicht «Schweizer Open-BIM-Standard» sagen**, wenn IDC oder openbim.ch gemeint sind.
2. **Statuscodes konfigurierbar machen**, nicht UK-Codes hartcodieren.
3. **Klassifikation als eigenes Metadatum** führen, nicht als Freitext.
4. **CDE-Zustände und Audit** als eigenes Modell bauen, nicht aus Dateiordnern ableiten.
5. **LOIN/IDM nicht mit IDS gleichsetzen.**
6. **Projektbezug:** EIR/BEP/Vertrag bleiben massgeblich; die Wiki liefert nur die technische Einordnung.

## 9. Schweizer Projektcheckliste

- [ ] EIR/BEP mit IFC-Version, MVD und Liefermeilensteinen.
- [ ] LOIN pro Phase und Zweck.
- [ ] IDS 1.0 für die prüfbaren Informationsanforderungen.
- [ ] Klassifikationssystem und Version (z. B. eBKP-H, AKS, Uniclass).
- [ ] Status-/Suitability-Codes und Übergangsregeln.
- [ ] CDE-Rollen, Rechte und Audit.
- [ ] BCF-Prozess: Datei oder API, Status, Zuständigkeit.
- [ ] bSDD-URIs, falls gefordert.
- [ ] IFC4.3-Alignment, falls Infrastruktur/Trassen betroffen.
- [ ] Abnahmeverfahren mit synthetischen und freigegebenen realen Modellen.

## 10. Zulässige und unzulässige Aussagen

**Zulässig:**

- «BauReady unterstützt einzelne CDE-Prinzipien wie Revisionen, Rechte und Audit.»
- «BauReady ist kein vollständiges ISO-19650-CDE.»
- «Die Statuscodes müssen projektbezogen vereinbart werden.»
- «IDC und openbim.ch sind Schweizer Praxisquellen, keine Normierungsbehörden.»

**Unzulässig:**

- «BauReady ist ISO-19650-zertifiziert.»
- «BauReady ist ein CDE nach ISO 19650.»
- «Die UK-Statuscodes sind der Schweizer Standard.»
- «IDC definiert den Schweizer Open-BIM-Standard.»

## 11. Quellen

- ISO 19650-1:2018: <https://www.iso.org/standard/68078.html>
- ISO 19650-2:2018: <https://www.iso.org/standard/68080.html>
- ISO 7817-1:2024: <https://www.iso.org/standard/82914.html>
- ISO BIM-Übersicht: <https://www.iso.org/sectors/building-construction/building-information-modelling>
- UK BIM Framework, CDE Guidance: <https://ukbimframework.org/wp-content/uploads/2020/09/Guidance-Part-C_Facilitating-the-common-data-environment-workflow-and-technical-solutions_Edition-1.pdf>
- IDC-Modellierungsempfehlung V1.1: <https://www.idc.ch/fileadmin/user_upload/Daten/pdf/bim/BIM_Modellierungsempfehlung_v1.1.pdf>
- openbim.ch Über uns: <https://openbim.ch/ueber-uns/>
