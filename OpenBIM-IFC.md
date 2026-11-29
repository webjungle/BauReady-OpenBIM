---
layout: default
---

<!-- openbim-source-hash: 27c91686a275a53a -->

[← Zur Übersicht](./)

# IFC

Stand: **29.11.2026**<br>
Normbasis: **ISO 16739-1:2024**, buildingSMART **IFC 4.3.2.0**<br>
BauReady-Status: **Teilweise belegt**

## 1. Was IFC ist

IFC (Industry Foundation Classes) ist ein offenes, herstellerneutrales Datenschema für Bauwerksinformationen. Es beschreibt unter anderem:

- Projektstruktur, Gebäude, Geschosse und Räume,
- physische Bauteile wie Wände, Decken, Rohre und Fenster,
- Beziehungen, Eigenschaftssätze, Mengen und Klassifikationen,
- Geometrie, Platzierungen und Koordinatensysteme,
- Infrastrukturobjekte wie Achsen, Trassen und lineare Platzierungen.

IFC ist **kein Dateiformat im engeren Sinn**, sondern ein Schema. Die gebräuchlichste Datei ist eine STEP-Physical-File-Datei (`.ifc`, IFC-SPF). Daneben existieren ifcXML und ifcZIP. Für den Austausch zählt nicht nur die Dateiendung, sondern das deklarierte Schema und die eingehaltene MVD.

## 2. Versionen und MVD

| Ebene              | Bedeutung                                                                                                                                      |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Schema**         | Die technische Struktur, z. B. IFC2X3, IFC4, IFC4X3_ADD2.                                                                                      |
| **MVD**            | Model View Definition: eine anwendungsspezifische Teilmenge des Schemas, z. B. IFC4 Reference View oder IFC4.3 Alignment View.                 |
| **Zertifizierung** | Formaler Nachweis einer Software gegenüber buildingSMART. Eine MVD-Zertifizierung ist **kein** automatischer Nachweis für jedes Projektmodell. |

Aktuelle Einordnung:

- **IFC 4.3.2.0** ist die aktuelle offizielle buildingSMART-Version und als **ISO 16739-1:2024** veröffentlicht.
- **IFC 4.0.2.1** (IFC4) und **IFC 2.3.0.1** (IFC2X3) sind ältere offizielle Versionen.
- IFC4.3 bringt insbesondere Infrastruktur: `IfcAlignment`, `IfcLinearPlacement` und zugehörige Geometrie. `IfcGridPlacement` ist ein älterer, ebenfalls blockierter Platzierungsfall.
- Eine Datei kann schema-valid sein und trotzdem eine MVD verfehlen. Umgekehrt kann eine MVD-Prüfung ohne volle Schema-Prüfung nicht belastbar sein.

## 3. Was «IFC-konform» bedeuten kann

Der Begriff ist ohne Zusatz zu breit. Sinnvoll sind diese Stufen:

1. **Parsbar:** Die Datei lässt sich öffnen.
2. **Schema-valid:** Die Datei entspricht dem deklarierten IFC-Schema.
3. **Normativ valid:** STEP-Syntax, Schema und normative IFC-Regeln sind eingehalten.
4. **MVD-konform:** Die Datei erfüllt eine definierte Model View.
5. **Zertifiziert:** Die Software hat ein buildingSMART-Zertifizierungsverfahren bestanden.

BauReady belegt heute **Stufe 1–2 für Teilmengen** und eine lokale technische Ausgabeprüfung. Es gibt **keine** Aussage zu Stufe 4–5.

## 4. BauReady-Stand

### 4.1 Lesen

Der IFC-Worker liest native Schemata für Vorschau und Kollisionsprüfung:

- IFC2X3,
- IFC4,
- IFC4X1,
- IFC4X2,
- IFC4X3,
- IFC4X3_TC1,
- IFC4X3_ADD1,
- IFC4X3_ADD2.

Die Liste steht in `SUPPORTED_CHECK_SCHEMAS` in `apps/ifc_worker/bauready_ifc/engine.py`. Der Lesepfad ist bewusst breiter als der Schreibpfad. Die Datei wird nicht umbenannt und nicht stillschweigend migriert.

### 4.2 Schreiben

Der sichere Schreibpfad ist enger:

- IFC2X3,
- IFC4,
- IFC4X3_ADD2.

Unterstützt werden lokale Platzierungen, Translation, Rotation um Z, Meter und Millimeter sowie georeferenzierte und Revit-lokale Ausgabe. Die technische Prüfung umfasst unter anderem:

- erneutes Öffnen der Ausgabedatei,
- Erhalt der Produkt-GlobalIds und IFC-Klassen,
- Weltmatrizen,
- Geometrie pro GlobalId,
- Kontrollpunkte und Toleranzen.

`COMPLETED` bedeutet **technische Fertigstellung**, nicht fachliche Freigabe und nicht Revit-Abnahme.

### 4.3 Bewusst blockiert

`docs/ifc-coordination/capability-matrix.json` und `docs/ifc-coordination/architecture.md` nennen:

- `IfcGridPlacement`,
- `IfcLinearPlacement` und alignment-abhängige Geometrie,
- Tilt, Spiegelung, nicht-uniforme oder unbekannte Skalierung,
- unterschiedliche CRS ohne explizit konfigurierte Projektionsengine,
- nicht-triviale WorldCoordinateSystem-Matrizen,
- ungeklärten vertikalen Bezug,
- grosse absolute Koordinaten direkt in Repräsentationen.

Diese Fälle werden **abgewiesen**, nicht approximiert. Das ist eine bewusste Sicherheitsgrenze. Für ein Projekt, das IFC4.3-Alignment verlangt, ist es trotzdem eine echte Lücke.

### 4.4 Validierung

Die lokale Ausgabeprüfung ruft `ifcopenshell.validate.validate(..., express_rules=False)` auf. Das prüft Syntax und Schema, aber nicht den vollen normativen Regelumfang des buildingSMART Validation Service. Details: [IFC-Validierung](OpenBIM-IFC-Validierung.md).

## 5. Was BauReady heute nicht ist

- **Kein IFC4.3-Alignment-View-Implementierung.** Achsen und lineare Platzierungen werden blockiert.
- **Keine MVD-Zertifizierung.** Es gibt keine buildingSMART-Zertifizierung.
- **Kein vollständiger IFC-Validator.** Die lokale Prüfung ist eine Teilmenge.
- **Keine automatische Schema-Migration.** IFC2X3 wird nicht stillschweigend zu IFC4.
- **Keine Garantie für jedes Projektmodell.** Die Nachweise sind synthetisch und dokumentationsbasiert; reale Modelle bleiben eine separate Abnahme.

## 6. Prüfcheckliste für ein IFC-Projekt

1. **Schema:** Welches IFC-Schema deklariert die Datei? Stimmt es mit der Anforderung?
2. **MVD:** Ist eine MVD gefordert? Welche?
3. **Syntax:** Lässt sich die Datei ohne Parserfehler öffnen?
4. **Schema:** Ist sie gegen das deklarierte Schema valid?
5. **Normregeln:** Wurde der buildingSMART Validation Service oder ein gleichwertiger Lauf verwendet?
6. **GlobalIds:** Bleiben sie bei einer Bearbeitung erhalten?
7. **Geometrie:** Stimmen Platzierung, Einheiten und Koordinaten?
8. **Georeferenz:** Sind CRS, Höhenbezug und Transformation eindeutig?
9. **Infrastruktur:** Werden Alignment/LinearPlacement benötigt? Dann ist BauReady heute nicht ausreichend.
10. **Abnahme:** Wer prüft mit welchem realen Modell, und was ist ausdrücklich nicht geprüft?

## 7. Zulässige und unzulässige Aussagen

**Zulässig:**

- «BauReady liest IFC2X3, IFC4 und IFC4.3 für Vorschau und Kollision, mit dokumentierten Sperren.»
- «BauReady schreibt IFC2X3, IFC4 und IFC4X3_ADD2 mit lokalen Placements.»
- «BauReady führt eine lokale Syntax-/Schema-Prüfung der Ausgabedatei durch.»

**Unzulässig ohne zusätzlichen Nachweis:**

- «BauReady ist IFC-konform.»
- «BauReady unterstützt IFC4.3 vollständig.»
- «BauReady ist IFC4.3 Alignment View zertifiziert.»
- «BauReady ist buildingSMART-zertifiziert.»

## 8. Quellen

- buildingSMART, Industry Foundation Classes: <https://www.buildingsmart.org/standards/bsi-standards/industry-foundation-classes>
- ISO 16739-1:2024: <https://www.iso.org/standard/84123.html>
- IFC 4.3 Dokumentation: <https://ifc43-docs.standards.buildingsmart.org/>
- BauReady-Code: `apps/ifc_worker/bauready_ifc/engine.py`, `docs/ifc-coordination/capability-matrix.json`, `docs/ifc-coordination/architecture.md`
