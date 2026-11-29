---
layout: default
---

<!-- openbim-source-hash: 27c91686a275a53a -->

[← Zur Übersicht](./)

# BCF 3.0

Stand: **29.11.2026**<br>
Normbasis: **buildingSMART BIM Collaboration Format 3.0**<br>
BauReady-Status: **Teilweise belegt: BCF-XML-Export, keine API, kein Import**

## 1. Was BCF ist

BCF (BIM Collaboration Format) ist ein offener Standard für **modellbezogene Issue-Kommunikation**. Ein BCF-Topic kann zum Beispiel eine Kollision, eine Qualitätsfeststellung, einen Änderungsvorschlag oder eine offene Frage beschreiben.

Ein BCF-Topic enthält typischerweise:

- Titel, Beschreibung, Status, Typ und Autor,
- einen oder mehrere Viewpoints mit Kamera, Auswahl, Sichtbarkeit und Schnittebenen,
- Kommentare und Verlauf,
- Snapshots,
- Referenzen auf Modelldateien,
- Dokumentreferenzen.

BCF ist **kein Modellcontainer**. Es enthält keine IFC-Bytes; es verweist auf Modelle.

## 2. Zwei Betriebsarten

BCF 3.0 existiert in zwei Formen, die oft verwechselt werden:

| Form        | Technik                                            | Einsatz                                                              |
| ----------- | -------------------------------------------------- | -------------------------------------------------------------------- |
| **BCF-XML** | ZIP-/Ordnerpaket mit XML-Dateien und PNG-Snapshots | Dateiaustausch, Archivierung, Import/Export zwischen Tools           |
| **BCF API** | REST-/JSON-Webservice                              | Direkte Zusammenarbeit, Issues in Echtzeit, Statusänderungen, Events |

Die BCF-API ist Mitglied der **OpenCDE-API-Familie**. Jede BCF-API-Implementierung muss die **OpenCDE Foundation API** umsetzen. Eine valide BCF-XML-Datei ist **kein** Nachweis für eine BCF-API.

## 3. BCF-XML 3.0

Ein BCF-Paket (`.bcfzip`) enthält typischerweise:

```text
bcf.version
project.bcfp
extensions.xml
<topic-guid>/
  markup.bcf
  viewpoint.bcfv
  snapshot.png
```

Wichtige Regeln:

- `bcf.version` nennt die BCF-Version, z. B. `3.0`.
- `project.bcfp` beschreibt das Projekt.
- `extensions.xml` definiert erlaubte Topic-Typen und -Status.
- `markup.bcf` enthält das Topic, Kommentare und Viewpoint-Referenzen.
- `.bcfv` enthält die Visualisierung (Kamera, Auswahl, Sichtbarkeit, Clipping, Linien).
- Ein Markup darf **maximal 1000 Komponenten** referenzieren. Das ist eine Performance-Grenze des Standards, keine Empfehlung für beliebig grosse Auswahlen.

Die XML-Dateien werden gegen die offiziellen BCF-3.0-XSD validiert. Eine XSD-Validierung beweist die strukturelle Gültigkeit, nicht die fachliche Richtigkeit der Inhalte.

## 4. BCF API 3.0

Die BCF-API 3.0 ist eine REST-/JSON-Spezifikation. Zentrale Ressourcen:

- Projekte,
- Topics,
- Kommentare,
- Viewpoints,
- Dokumente und Dokumentreferenzen,
- Dateireferenzen,
- Events.

Die API verlangt unter anderem Authentifizierung, Berechtigungen, Pagination und die OpenCDE Foundation API. Ein vollständiger API-Nachweis braucht mindestens zwei Clients, eine Fremdsystem-Abnhame und Tests für Rechte, Fehlerfälle und Reconnect.

## 5. BauReady-Stand

### 5.1 Belegt

- `apps/ifc_worker/bauready_ifc/bcf.py` schreibt **BCF-XML 3.0**.
- `bcf.version` enthält `VersionId="3.0"`.
- Es gibt `project.bcfp`, `extensions.xml`, je Topic `markup.bcf`, Viewpoint und PNG.
- Die XML-Dateien werden mit `lxml` gegen die mitgelieferten offiziellen BCF-3.0-XSD geprüft.
- Topics enthalten Titel, Beschreibung, Status, Typ, Autor, Kommentare, Kamera, Auswahl, Sichtbarkeit, Komponentenfarben, Messlinie und eine begrenzende Schnittebene.
- Der Snapshot wird aus der tatsächlich berechneten Geometrie erzeugt.
- IFC-Dateien werden weder verändert noch in das BCF kopiert.

### 5.2 Nicht belegt

- **Kein BCF-Import.** Ein BCF-Paket aus Solibri, BIMcollab oder Revit kann nicht in BauReady zurückgelesen werden.
- **Keine BCF-API.** Es gibt keine REST-/JSON-Endpunkte, keine OpenCDE Foundation API und keine Events.
- **Kein echter Fremdprogramm-Import.** Der Export ist XSD-validiert, aber nicht in einem Fremdsystem abgenommen.
- **Keine Revit-Abnahme.** Die Revit-Kopplung ist ein separater Prüfpunkt.
- **Keine Teilflächenfarbe.** BCF-Komponentenfarben betreffen ganze Bauteile; eine identische örtliche Teilflächenfarbe in Fremdsoftware ist nicht zugesichert.

## 6. Konformitätsstufen

| Stufe                            | Nachweis                                                         | BauReady                       |
| -------------------------------- | ---------------------------------------------------------------- | ------------------------------ |
| **BCF-XML strukturell gültig**   | XSD-Validierung                                                  | Ja, für den Export             |
| **BCF-XML fachlich vollständig** | Alle relevanten Felder, stabile GUIDs, Kommentare, Viewpoints    | Teilweise; Export, kein Import |
| **BCF-Round-Trip**               | Export → Fremdsystem → Import → gleiche Topics/Status/Kommentare | Nein                           |
| **BCF-API 3.0**                  | REST-Endpunkte, Auth, Foundation API, Events                     | Nein                           |
| **OpenCDE-Integration**          | Foundation API und BCF-API in einem Client                       | Nein                           |

## 7. Prüfcheckliste

1. **XSD:** Validiert das Paket gegen BCF 3.0?
2. **GUIDs:** Bleiben Topic-, Kommentar- und Viewpoint-GUIDs stabil?
3. **Status:** Sind Status und Typ in `extensions.xml` erlaubt?
4. **Viewpoint:** Sind Kamera, Auswahl und Clipping konsistent?
5. **Snapshot:** Zeigt er die tatsächliche Fundstelle?
6. **Komponenten:** Bleibt die Auswahl unter 1000 Komponenten?
7. **Import:** Kann ein Fremdsystem das Paket lesen?
8. **Rückkanal:** Kann BauReady ein Fremd-BCF wieder importieren?
9. **API:** Gibt es Auth, Rechte, Pagination und Events?
10. **Abnahme:** Wer prüft mit welchem Fremdsystem und welchem Testmodell?

## 8. Zulässige und unzulässige Aussagen

**Zulässig:**

- «BauReady exportiert BCF-XML-3.0-Pakete und validiert sie gegen die offiziellen XSD.»
- «BauReady erzeugt BCF-Topics für Kollisionen und Warnungen.»
- «BauReady unterstützt heute keinen BCF-Import und keine BCF-API.»

**Unzulässig ohne zusätzlichen Nachweis:**

- «BauReady ist BCF-3.0-konform» — ohne Qualifier zu XML/API.
- «BauReady ist BCF-API-konform.»
- «BauReady ist OpenCDE-konform.»
- «BCF enthält das IFC-Modell.»

## 9. Quellen

- buildingSMART BCF: <https://www.buildingsmart.org/standards/bsi-standards/bim-collaboration-format/>
- BCF-XML: <https://github.com/buildingSMART/BCF-XML>
- BCF-API: <https://github.com/buildingSMART/BCF-API>
- OpenCDE Foundation API: <https://github.com/buildingSMART/foundation-API>
- BauReady-Code: `apps/ifc_worker/bauready_ifc/bcf.py`, `docs/ifc-coordination/clash-checks.md`, `docs/ifc-coordination/studies-and-library.md`
