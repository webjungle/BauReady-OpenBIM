---
layout: default
---

<!-- openbim-source-hash: 27c91686a275a53a -->

[← Zur Übersicht](./)

# Standards-Übersicht

Stand: **29.11.2026**<br>
Zweck: Die Bausteine von openBIM sauber auseinanderhalten. Nicht alles, was «Standard» genannt wird, ist eine Norm; nicht alles, was eine Norm ist, ist eine Datei.

## 1. Was openBIM leisten will

openBIM bedeutet vereinfacht: **Bauwerksinformationen werden herstellerneutral über offene Standards ausgetauscht.** Ein Modell, ein Issue oder eine Anforderung soll nicht an die Software eines Anbieters gebunden sein.

Das ist ein Zusammenspiel aus mehreren Schichten:

```text
Projektanforderungen (EIR, BEP, LOIN)
        │
        ▼
IDS 1.0 ──► IFC-Modell ──► IFC-Validierung
        │                       │
        └──────────┬────────────┘
                   ▼
             BCF (XML/API)
                   │
                   ▼
        CDE / ISO 19650 (Prozess)
```

bSDD liegt quer dazu: Es liefert **Bedeutungen und URIs** für Klassen, Eigenschaften und Materialien, die in IFC und IDS referenziert werden.

## 2. Die Bausteine

| Baustein                         | Was es ist                                                                                                  | Verbindlichkeit                                                                    | BauReady heute                                                        |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **IFC**                          | Offenes Datenschema für Bauwerksinformationen; ISO 16739-1:2024, aktuelle buildingSMART-Version IFC 4.3.2.0 | Internationale Norm und buildingSMART-Standard                                     | Teilweise: Lesen mehrerer Schemata, Schreiben einer engeren Teilmenge |
| **IDS 1.0**                      | XML-/XSD-Standard für maschinenlesbare Informationsanforderungen                                            | Offizieller buildingSMART-Standard seit 01.06.2024                                 | Offen                                                                 |
| **BCF 3.0**                      | Standard für Issue-Kommunikation; dateibasiert (BCF-XML) oder als REST-API                                  | Offizieller buildingSMART-Standard                                                 | Teilweise: XML-Export, keine API, kein Import                         |
| **bSDD**                         | Datenwörterbuch-Dienst von buildingSMART                                                                    | **Kein Standard**, sondern ein Service; umsetzungsnah zu ISO 12006-3, 23386, 23387 | Offen                                                                 |
| **IFC Validation Service**       | Online-/Open-Source-Dienst zur IFC-Konformitätsprüfung                                                      | **Kein Standard**, sondern ein Prüfdienst                                          | Teilweise: lokale IfcOpenShell-Prüfung, nicht der volle Umfang        |
| **ISO 19650-1/-2**               | Informationsmanagement mit BIM; CDE-Prozesse                                                                | Internationale Norm                                                                | Teilweise: Ablage/Revisionen/Audit, keine vollständige CDE            |
| **ISO 7817-1**                   | Level of Information Need (LOIN)                                                                            | Internationale Norm, ersetzt EN 17412-1:2020                                       | Offen                                                                 |
| **ISO 29481-1/-2**               | Information Delivery Manual (IDM) und Interaktionsframework                                                 | Internationale Norm                                                                | Offen                                                                 |
| **ISO 12006-2**                  | Klassifikationsframework für Bauwerksinformationen                                                          | Internationale Norm                                                                | Offen; interne FDK-Klassifikation ist kein ISO-12006-2-Nachweis       |
| **MVD**                          | Model View Definition: anwendungsspezifische IFC-Teilmenge                                                  | buildingSMART-Spezifikation                                                        | Offen; keine MVD-Zertifizierung                                       |
| **buildingSMART-Zertifizierung** | Formales Software-/IFC-Zertifizierungsprogramm                                                              | Organisatorischer Nachweis                                                         | Nicht belegt                                                          |

## 3. Normativ, Dienst oder Praxisleitfaden?

Diese Unterscheidung ist für Ausschreibungen und für die Wiki wichtig.

### Normativ

- **ISO 16739-1:2024** (IFC-Datenschema)
- **ISO 19650-1:2018 / -2:2018** (Informationsmanagement; Teil 1 2024 bestätigt, Überarbeitung in Arbeit)
- **ISO 7817-1:2024** (LOIN)
- **ISO 29481-1/-2** (IDM)
- **ISO 12006-2** (Klassifikationsframework)
- **buildingSMART IDS 1.0** und **BCF 3.0** als offizielle buildingSMART-Standards

### Dienst, kein Standard

- **bSDD** ist ein Service. Die zugrunde liegenden Konzepte sind in ISO 12006-3, ISO 23386 und ISO 23387 beschrieben. bSDD ist **keine** Projekt- oder Produktdatenbank und **kein** Ersatz für IDS.
- **IFC Validation Service** ist ein Prüfdienst. Er prüft IFC gegen Syntax, Schema und normative IFC-Regeln, aber **keine** projektspezifischen Anforderungen. Er ist **keine** Zertifizierung.
- **IDS-Softwareliste** ist eine von Anbietern selbst gepflegte Liste. buildingSMART prüft die Einträge nicht; sie ist **keine** Zertifizierungsliste.

### Praxisquelle, keine Norm

- **IDC** ist ein Schweizer Distributor für ArchiCAD, Solibri, BIMcloud und BIMx. Die «BIM-Modellierungsempfehlung» ist eine **ArchiCAD-spezifische** Praxisanleitung, keine Norm.
- **openbim.ch** ist der Verband Schweizer BIM-Softwarelieferanten. Der Verband fördert open BIM, vernetzt und wirkt in Gremien mit; er ist **keine Normierungsbehörde**.

## 4. Versionen und ihre Bedeutung

| Standard   | Aktueller Stand                                      | Wichtig für BauReady                                                                                           |
| ---------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| IFC        | 4.3.2.0, ISO 16739-1:2024                            | IFC4.3 bringt Infrastruktur (u. a. Alignment, LinearPlacement); BauReady blockiert diese Fälle im Schreibpfad. |
| IDS        | 1.0 seit 01.06.2024; 1.1/2.0 in Diskussion           | IDS 1.0 ist der stabile Zielstandard; 1.1/2.0 nicht als gegeben vorwegnehmen.                                  |
| BCF        | 3.0                                                  | BCF-XML und BCF-API sind zwei Betriebsarten; BauReady kann nur XML-Export.                                     |
| bSDD       | laufender Dienst; IFC4.3-Dictionary verfügbar        | URIs müssen erhalten bleiben; bSDD ist kein lokales Projektwörterbuch.                                         |
| ISO 19650  | 2018; Teil 1 2024 bestätigt; Überarbeitung in Arbeit | CDE-Mindestmerkmale gelten; nationale Statuscodes sind nicht universell.                                       |
| ISO 7817-1 | 2024                                                 | LOIN ist mehr als eine Property-Liste; IDS deckt nur alphanumerische Teile ab.                                 |

## 5. Was die Standards voneinander unterscheiden

### IFC ist nicht IDS

IFC beschreibt **das Modell**. IDS beschreibt **die Anforderung an das Modell**. Ein IFC-Modell kann schema-valid sein und trotzdem die Projektanforderung verfehlen. Ein IDS-Checker kann eine Anforderung prüfen, aber keine Geometrie validieren.

### IDS ist nicht IFC-Validierung

Die IFC-Validierung prüft, ob die Datei gegen IFC-Syntax, Schema und normative IFC-Regeln gültig ist. IDS prüft, ob das Modell die **projektspezifischen** Informationsanforderungen erfüllt. Beides ist nötig und beides ist nicht dasselbe.

### BCF ist kein Modellcontainer

BCF transportiert Issues, Kommentare, Viewpoints und Snapshots. Es enthält **keine IFC-Bytes**. Ein BCF-Paket verweist auf Modelle, kopiert sie aber nicht.

### bSDD ist kein Klassifikationsersatz

bSDD liefert Definitionen und URIs. Es ersetzt keine Projektklassifikation (z. B. eBKP-H, AKS, Uniclass, OmniClass) und keine Projektanforderung. Es kann diese aber referenzieren.

### ISO 19650 ist kein Dateiformat

ISO 19650 beschreibt Informationsmanagement und CDE-Prozesse. Ein Tool ist nicht «ISO-19650-zertifiziert», nur weil es Dateien versioniert. Entscheidend sind eindeutige Container, Status/Suitability, Revision, Klassifikation, Zustandswechsel, Audit und Zugriff.

## 6. Schweizer Einordnung

Die von der Aufgabe verlinkten IDC-Seiten sind eine **Hersteller-/Distributor-Perspektive**:

- `idc.ch/bim/open-bim/open-bim-standards` ist eine Übersichtsseite, keine Normquelle.
- `idc.ch/bim/open-bim/bim-modellierungsempfehlung` verweist auf die PDF-Empfehlung V1.1 für ArchiCAD (2024). Sie beschreibt strukturierte Modellierung, Klassifikation, Eigenschaften und IFC-Mapping für ArchiCAD.
- `idc.ch/bim/open-bim/bim-workflow` beschreibt einen praktischen Workflow, keine normative Anforderung.
- `openbim.ch/ueber-uns/` beschreibt den Verband Schweizer BIM-Softwarelieferanten; er ist keine Normierungsbehörde.

Für BauReady heisst das: Diese Quellen sind **nützlich für Modellierungsqualität und Praxisnähe**, aber sie dürfen nicht als «der Schweizer Open-BIM-Standard» zitiert werden. Normativ bleiben buildingSMART und ISO; projektbezogen bleiben EIR, BEP und Vertrag.

## 7. Minimales Merkblatt für Ausschreibungen

Wenn ein Projekt «openBIM» verlangt, sollten mindestens diese Punkte geklärt werden:

1. **IFC-Version und MVD:** IFC2X3, IFC4, IFC4.3? Reference View, Alignment View, eigene MVD?
2. **IDS:** Gibt es `.ids`-Dateien? Wer prüft sie? Welche Facets sind Pflicht?
3. **BCF:** Dateibasiert oder API? Welche Status? Wer importiert?
4. **bSDD:** Werden URIs verlangt? Welche Dictionaries/Versionen?
5. **Validierung:** Reicht Schema-Validierung, oder ist der buildingSMART Validation Service gefordert?
6. **CDE:** Welche Status-/Suitability-Codes, Klassifikation und Zustandswechsel gelten?
7. **Abnahme:** Wer prüft mit welchen Testmodellen, und was ist ausdrücklich nicht geprüft?

Ohne diese sieben Punkte ist «openBIM» zu unscharf für eine belastbare Zusage.

## 8. Weiterlesen

- [IFC](OpenBIM-IFC.md)
- [IDS](OpenBIM-IDS.md)
- [BCF](OpenBIM-BCF.md)
- [IFC-Validierung](OpenBIM-IFC-Validierung.md)
- [bSDD](OpenBIM-bSDD.md)
- [Schweiz und ISO 19650](OpenBIM-Schweiz-und-ISO-19650.md)
- [Quellen](OpenBIM-Quellen.md)
