---
layout: default
---

<!-- openbim-source-hash: 3f04a33a2bb28f4a -->

[← Zur Übersicht](./)

# IDS-1.0-MVP: Plan und Worker-Kern für einen belegbaren Checker

Stand: **29.11.2026**<br>
Status: **Worker-Kern implementiert. XSD-Audit, Parser, sechs Facets, fail-closed Status, CLI-Operation `IDS` und eine synthetische Python-Testmatrix sind vorhanden. API, Queue, Datenbank und UI sowie die offiziellen buildingSMART-Testfälle und die fachliche Abnahme sind offen. Kein Deployment, keine Konformitätsaussage.**<br>
Bezug: [IDS 1.0](OpenBIM-IDS.md) · [Lücken und Roadmap](OpenBIM-Luecken-und-Roadmap.md) · [BauReady-Abgleich](OpenBIM-BauReady-Abgleich.md)

## 1. Entscheidung

Der MVP prüft **externe IDS-1.0-Dateien gegen IFC-Modelle** und liefert einen reproduzierbaren, pro Objekt nachvollziehbaren Bericht. Er ist **kein IDS-Editor**, kein Geometriecheck und keine Konformitätserklärung.

Die technische Kernentscheidung lautet:

> Der P0-Spike mit `ifctester==0.8.5` wurde in einer isolierten Umgebung durchgeführt. `ifctester` wird **nicht** als Laufzeitabhängigkeit übernommen. Der Worker verwendet einen eigenen, kleinen Evaluator auf Basis von `ifcopenshell==0.8.5` und `lxml`; die offizielle IDS-1.0-XSD wird lokal gebündelt und ohne Netzwerk aufgelöst.

Gründe gegen `ifctester` als Laufzeitengine:

- Die Lizenz ist LGPL-3.0+; eine Freigabe für Worker und Weitergabe liegt nicht vor.
- Der Spike brachte 29 zusätzliche Pakete und damit unnötige Angriffs- und Wartungsfläche.
- `ifctester` liefert keine explizite fail-closed-`UNSUPPORTED`-Semantik; mindestens eine XSD-Restriction (`totalDigits`) wurde still ignoriert.
- Die offizielle IDS-XSD prüft strukturell, aber nicht jede fachliche Semantik; eine eigene, dokumentierte Auswertung ist für den MVP transparenter.

Der eigene Evaluator ist kein Versprechen vollständiger IDS-Konformität. Er deckt den unten dokumentierten MVP-Kern ab und markiert alles andere als `UNSUPPORTED`.

### 1.1 Implementierungsstand 29.11.2026

**Vorhanden:**

- offizielle `ids.xsd` und die benötigten W3C-Importe liegen unverändert unter `apps/ifc_worker/bauready_ifc/ids/schemas/`; die SHA-256-Werte aller gebündelten Schemas werden beim Laden geprüft,
- lokaler Resolver ohne Netzwerk, DTD- oder externe Entity-Auflösung,
- XSD-Audit mit Zeile/Spalte bei Strukturfehlern,
- Parser für `info`, Specifications, Applicability und Requirements,
- alle sechs Facets: Entity, Attribute, Property, Classification, Material, PartOf,
- Applicability-Cardinality `required`/`optional`/`prohibited`, Requirements-Cardinality `required`/`optional`/`prohibited`,
- Restrictions für Enumeration, Pattern, Bounds und Length; unbekannte Restrictions werden `UNSUPPORTED`,
- Ergebnis pro Specification und Objekt mit GlobalId, Status und Begründung,
- deterministischer JSON-Bericht mit IDS-Hash, IFC-Hash, Engine- und Schema-Version, ohne lokale Pfade,
- Worker-CLI-Operation `IDS` mit Request-/Result-Datei und `IDS_RESULT`-Artefakt,
- synthetische Python-Testmatrix in `apps/ifc_worker/tests/test_ids.py` (20 Tests am 29.11.2026).

**Noch offen:**

- API, Queue-Modus, Datenbanktabellen/Constraints und UI,
- offizielle buildingSMART-IDS-Testcases als externe Fixtures,
- synthetische IFC2X3- und IFC4X3-ADD2-Modelle; aktuell ist die Testmatrix IFC4-basiert,
- Property-Vererbung, Typobjekte und Materiallayer als eigene Fixtures,
- Performance-/Speichertest auf dem Worker-Profil,
- fachliche Abnahme durch Luca und Claim-Review.

Der Worker-Kern ist damit ein belegbarer technischer Zwischenstand, **kein** fertiger Produktpfad und **keine** IDS-Zertifizierung.

## 2. Ziel und Nicht-Ziel

### 2.1 Ziel

1. Eine `.ids`-Datei hochladen und gegen das offizielle IDS-1.0-XSD prüfen.
2. Die IDS-Struktur zusätzlich auf offensichtliche semantische Probleme linten.
3. Die sechs IDS-1.0-Facets für einen definierten Kern auswerten.
4. Pro Spezifikation und Objekt `PASS`, `FAIL`, `NOT_APPLICABLE` oder `UNSUPPORTED` melden.
5. Einen JSON-Bericht mit IDS-Hash, IFC-Hash, Engine-Version und Begründung erzeugen.
6. Den Lauf über die bestehende IFC-Queue, API und Modelloberfläche zugänglich machen.
7. Nicht unterstützte Fälle **fail-closed** behandeln: niemals stillschweigend als bestanden.

### 2.2 Nicht im MVP

- IDS-Authoring oder ein visueller IDS-Editor.
- IDS 1.1 oder 2.0.
- bSDD-Auflösung von URIs; URIs werden nur als Zeichenketten verglichen.
- Geometrie, Kollisionen, Abstände, Flächen oder berechnete Werte.
- Automatische Modellkorrektur.
- Vollständige semantische Qualitätsprüfung einer IDS-Datei.
- BCF-Export für IDS-Findings; optionaler Folgeschritt, nicht MVP.
- Zertifizierung oder eine Aussage «BauReady ist IDS-konform».

### 2.3 Definition of Done

Der MVP ist fertig, wenn:

- eine gültige IDS-1.0-Datei hochgeladen, auditiert und gegen ein synthetisches IFC-Modell geprüft werden kann,
- ungültige IDS-Dateien mit einer verständlichen Fehlermeldung abgelehnt werden,
- jeder unterstützte Facet mindestens einen positiven und einen negativen Testfall pro IFC-Zielschema hat,
- jeder `PASS` auf eine tatsächlich geprüfte Anforderung zurückführbar ist,
- nicht unterstützte Fälle sichtbar als `UNSUPPORTED` erscheinen,
- der Bericht bei gleicher Eingabe und gleicher Engine deterministisch ist,
- die Testmatrix und die Aussagen von Luca fachlich abgenommen sind.

## 3. Fachlicher Umfang

### 3.1 IDS-Audit: strukturell, nicht vollständig

Der MVP prüft:

- XML-Wohlgeformtheit,
- Namespace und Root-Element `ids:ids`,
- Validierung gegen das offizielle IDS-1.0-XSD,
- mindestens eine Spezifikation,
- nicht-leere Applicability,
- bekannte Facets und bekannte Parameter,
- gültige `ifcVersion`-Liste,
- gültige Cardinalities,
- unterstützte Restrictions.

Das ist ein **struktureller Audit**. Eine IDS-Datei kann XSD-valide sein und trotzdem fachlich sinnlos oder schlecht formuliert. Der MVP behauptet deshalb nicht, ein vollständiges IDS-Authoring-Audit zu liefern.

### 3.2 Facets

| Facet              | Parameter im MVP                          | Auswertung                                                                             |
| ------------------ | ----------------------------------------- | -------------------------------------------------------------------------------------- |
| **Entity**         | IFC-Klasse, `predefinedType`              | Exakte Klassenauflösung; `predefinedType` nur bei passender IFC-Entität.               |
| **Attribute**      | Name, Wert                                | IFC-Attribut lesen; Wert als einfachen Wert oder Restriction vergleichen.              |
| **Property**       | Property Set, Base Name, Wert, `dataType` | Property Sets und Properties lesen; Vererbung und Typobjekte berücksichtigen.          |
| **Classification** | System, Wert, `uri`                       | `IfcClassification`/`IfcClassificationReference` lesen; System und Wert vergleichen.   |
| **Material**       | Wert, `uri`                               | Direkte Materialien, Materiallayer und Materialzuordnungen lesen.                      |
| **PartOf**         | Entity, Relationship                      | Sechs IDS-Relationen rekursiv auswerten; ohne Relationship alle sechs berücksichtigen. |

Die Applicability-Facets werden **miteinander** verknüpft: Ein Objekt muss alle Applicability-Facets erfüllen. Die Requirements-Facets einer Spezifikation werden ebenfalls **alle** geprüft. Spezifikationen sind voneinander unabhängig.

### 3.3 Restrictions

Der MVP unterstützt die vier in der IDS-1.0-Dokumentation genannten Restriction-Gruppen:

| Gruppe          | Unterstützung                                             |
| --------------- | --------------------------------------------------------- |
| **Enumeration** | Wert muss einem der erlaubten Werte entsprechen.          |
| **Pattern**     | XSD-Regex; keine PCRE-Sonderfälle.                        |
| **Bounds**      | Minimum/Maximum, inklusiv und exklusiv; numerische Werte. |
| **Length**      | exakte Länge, `minLength`, `maxLength`; Zeichenketten.    |

Alles andere wird nicht geraten. Eine nicht unterstützte Restriction führt für die betroffene Anforderung zu `UNSUPPORTED`, nicht zu `PASS`.

### 3.4 Cardinality

**Applicability** verwendet `minOccurs`/`maxOccurs`:

| Fall           | Bedeutung                                                                 |
| -------------- | ------------------------------------------------------------------------- |
| **required**   | Mindestens ein passendes Objekt muss existieren; sonst `FAIL`.            |
| **optional**   | Kein passendes Objekt ist zulässig; dann `NOT_APPLICABLE`.                |
| **prohibited** | Kein passendes Objekt darf existieren; Requirements werden nicht geprüft. |

**Requirements** verwenden das Attribut `cardinality`:

| Fall           | Bedeutung                                                                   |
| -------------- | --------------------------------------------------------------------------- |
| **required**   | Die Anforderung muss vorhanden und erfüllt sein.                            |
| **optional**   | Fehlen ist zulässig; wenn vorhanden, muss der Wert den Constraint erfüllen. |
| **prohibited** | Die Anforderung darf nicht vorhanden sein; ein Treffer ist ein Fehler.      |

Das Entity-Requirement hat laut IDS 1.0 keine Cardinality und gilt immer als `required`.

### 3.5 IFC-Versionen und Einheiten

- `ifcVersion` ist im XSD eine Liste. Der MVP akzeptiert `IFC2X3`, `IFC4` und `IFC4X3_ADD2`.
- Das Modell muss zu mindestens einer Spezifikationsversion passen. Ein Modellschema, das nicht in der Liste steht, führt zu `NOT_APPLICABLE`; ein vom Werkzeug nicht unterstütztes Schema zu `UNSUPPORTED`.
- Es werden keine IFC4X3-Zwischenstände stillschweigend auf `IFC4X3_ADD2` abgebildet. Eine Normalisierung braucht eine dokumentierte, getestete Regel; sonst gilt `UNSUPPORTED`.
- Numerische Property- und Attributwerte werden gemäss den IDS-1.0-Einheitenhinweisen behandelt. Wenn eine Einheit nicht sicher umgerechnet werden kann, wird die Anforderung `UNSUPPORTED`.

### 3.6 Ergebnisstatus

| Status             | Bedeutung                                                                                                                                |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **PASS**           | Alle anwendbaren Objekte erfüllen alle geprüften Anforderungen; keine offenen oder nicht geprüften Teile.                                |
| **FAIL**           | Mindestens eine erforderliche Anforderung ist verletzt, eine verbotene ist vorhanden oder eine required-Applicability hat keine Treffer. |
| **NOT_APPLICABLE** | Die Spezifikation trifft auf dieses Modell nicht zu, z. B. optionale Applicability ohne Treffer oder nicht passende IFC-Version.         |
| **UNSUPPORTED**    | Ein Facet, eine Restriction, eine Relation, ein Datentyp oder eine IFC-Version wird nicht sicher unterstützt.                            |

Zusätzlich gibt es auf Laufebene `INVALID_IDS`, `MODEL_ERROR` und `ENGINE_ERROR`. Diese dürfen nie als fachliches `PASS` erscheinen.

## 4. Architektur

### 4.1 Engine-Schnittstelle

Die Fachlogik liegt im Worker-Kern:

```text
parse_ids(bytes) -> IdsDocument
evaluate(document, model_path) -> report
run_ids(request, output_dir) -> WorkerResult
```

`run_ids` prüft Hashes und Dateigrenzen, ruft Parser und Evaluator auf und schreibt das `IDS_RESULT`-JSON. Die API und die UI kennen keine Evaluator-Objekte, nur das Ergebnisformat. Es gibt bewusst keinen `ifctester`-Adapter.

**Entscheid:** eigener Evaluator, keine `ifctester`-Laufzeitabhängigkeit.

Der Spike prüfte `ifctester==0.8.5` mit `ifcopenshell==0.8.5`. Die Bibliothek unterstützt alle sechs Facets, erfüllt aber die fail-closed-Anforderung nicht ausreichend und bringt eine ungeklärte LGPL-3.0+-Nutzung sowie 29 zusätzliche Pakete mit. Der eigene Evaluator ist bewusst schmal:

- `ifcopenshell` bleibt die einzige IFC-Laufzeitbasis; `lxml` ist bereits im Lockfile.
- Jede nicht sicher auswertbare Facette, Restriction, Relation oder IFC-Version wird `UNSUPPORTED`.
- Es gelangen keine Engine-Objekte an API oder UI; der Worker liefert nur das JSON-Ergebnis.
- Die offiziellen Testfälle bleiben eine spätere, separate Fixture-Aufgabe; die aktuelle Matrix ist synthetisch.

### 4.2 Komponenten

| Komponente                   | Aufgabe                                                                  |
| ---------------------------- | ------------------------------------------------------------------------ |
| `bauready_ifc/ids/spec.py`     | XML lesen, XSD validieren, in interne Spezifikationsstruktur übersetzen. |
| `bauready_ifc/ids/evaluate.py` | Facet-Auswertung, Cardinality und deterministischer Bericht.             |
| `bauready_ifc/ids/__init__.py` | `run_ids`: Hashes prüfen, Bericht schreiben, Worker-Ergebnis bauen.       |
| `bauready_ifc/ids/schemas/`    | Offizielles IDS-1.0-XSD, Importe, Quelle und Checksummen.                |
| `bauready_ifc/cli.py`          | Operation `IDS` dispatcht den Worker-Kern.                               |
| `apps/worker/index.ts`         | **Offen:** Queue-Modus `IDS`, Staging, Fortschritt und Artefakt.           |
| `packages/ifc-checks`          | **Offen:** Job-Vertrag, Start/Liste/Ergebnis, Idempotenz, Audit.          |
| `app/api/v1/ids-*`             | **Offen:** Upload, Start, Status und Ergebnis.                           |
| `app/app/models/ids`           | **Offen:** Upload, Lauf-Liste, Ergebnisansicht.                          |

### 4.3 Datenfluss

```text
IDS-Upload
  -> XSD-Audit und Struktur-Lint
  -> unveränderliche IDS-Spezifikation speichern
  -> Modellrevision auswählen
  -> Job mit mode='IDS' anlegen
  -> Worker lädt IDS + IFC, prüft und schreibt IDS_RESULT
  -> API liefert Ergebnis
  -> UI zeigt Spezifikationen, Objekte und nicht geprüfte Teile
```

### 4.4 Queue und Artefakte

Der bestehende Queue-Modus wird erweitert:

- `mode='IDS'` in beiden Mode-Constraints (`packages/ifc-checks/src/migration.ts` und `packages/ifc-studies/src/migration.ts`),
- `IDS` im `IfcJob`-Typ in `apps/worker/index.ts`,
- Phase `auditing_ids`,
- eigener Zweig in `processIfcJob`, der `prepareIdsRequest` aufruft,
- neuer Artefakttyp `IDS_RESULT` (JSON).

`IDS_RESULT` wird nicht als `CHECK`-Ergebnis ausgegeben. Die beiden Verträge sind unterschiedlich; eine Wiederverwendung von `CheckResult` würde die Typen verwässern und die Abnahme erschweren.

### 4.5 Datenmodell

Neue Tabelle `ids_specs`:

```text
id                 text primary key
organization_id    text not null
project_id         text not null
name               text not null
version            text
ifc_versions       text[] not null
source_hash        text not null
storage_key        text not null
size_bytes         integer not null
uploaded_by        text not null
validation_status  text not null check (validation_status in ('VALID','INVALID'))
validation_errors  jsonb not null default '[]'
created_at         timestamptz not null default now()
unique (organization_id, project_id, source_hash)
```

Die IDS-Datei ist unveränderlich. Eine neue Datei ergibt einen neuen Datensatz; es gibt im MVP keine Revisionskette und kein Überschreiben.

Der Job verwendet die vorhandene Tabelle `ifc_alignment_jobs`:

- `source_version_id` = Modellquelle,
- `mode='IDS'`,
- `source_hash` = IFC-Hash,
- `config_hash` = Hash aus Engine-Version, IDS-Hash, IFC-Hash und Optionen,
- `assumptions` enthält `idsSpecId`, `idsHash`, `modelRevisionId`, `modelSchema` und `engine`, aber nicht die vollständige XML-Datei.

### 4.6 API

| Methode | Pfad                          | Zweck                                                  |
| ------- | ----------------------------- | ------------------------------------------------------ |
| `POST`  | `/api/v1/ids-specs`           | IDS-Datei hochladen, XSD-auditieren und speichern.     |
| `GET`   | `/api/v1/ids-specs`           | IDS-Spezifikationen des Projekts auflisten.            |
| `GET`   | `/api/v1/ids-specs/:id`       | Metadaten und Audit-Ergebnis lesen.                    |
| `POST`  | `/api/v1/ids-runs`            | Lauf für Modellrevision und IDS-Spezifikation starten. |
| `GET`   | `/api/v1/ids-runs`            | Läufe auflisten.                                       |
| `GET`   | `/api/v1/ids-runs/:id`        | Status und Zusammenfassung lesen.                      |
| `GET`   | `/api/v1/ids-runs/:id/result` | Vollständiges JSON-Ergebnis lesen.                     |

Regeln:

- Session, Projektzugriff und `ifc:coordinate`-Berechtigung wie bei den bestehenden IFC-Prüfungen.
- `enforceOrigin` für alle schreibenden Aufrufe.
- Upload maximal 2 MiB; XML nur als UTF-8; Dateiname wird nicht als Pfad verwendet.
- Idempotenz über `requestId`; gleicher Request liefert denselben Lauf, geänderter Inhalt mit gleicher ID wird abgelehnt.
- Alle Abfragen sind auf `organization_id` und `project_id` eingeschränkt; fremde IDs liefern `404`.
- Fehler: `422` für ungültiges IDS, `413` für zu grosse Dateien, `403` für fehlende Berechtigung, `409` für Idempotenzkonflikt.

### 4.7 UI

Neue Seite `/app/models/ids`, eingebunden in die bestehende IFC-Modellshell:

1. **IDS hochladen:** Datei wählen, Audit-Ergebnis lesen, speichern.
2. **Lauf starten:** Modellrevision und IDS-Spezifikation wählen.
3. **Lauf-Liste:** Status, Modell, IDS, Datum, Zusammenfassung.
4. **Ergebnis:** Spezifikationen aufklappen; pro Spezifikation Applicability, Requirements und Objektliste.
5. **Filter:** `FAIL`, `UNSUPPORTED`, GlobalId, Spezifikations-ID.
6. **Download:** JSON-Bericht.

Die UI zeigt dauerhaft:

> «IDS-Prüfung: alphanumerische Anforderungen. Keine Geometrie, keine Zertifizierung, kein vollständiger IDS-Authoring-Audit.»

`UNSUPPORTED` wird nicht als grüner Haken dargestellt. Die Summe zeigt immer auch die nicht geprüften Teile.

## 5. Ergebnisformat

Das JSON ist versioniert, stabil sortiert und enthält keine unnötigen Freitexte aus dem Modell. Beispiel:

```json
{
  "version": 1,
  "engine": "bauready-ids-1",
  "ids": { "name": "Beispiel", "hash": "sha256:…", "xsd": "1.0.0" },
  "model": { "revisionId": "…", "hash": "sha256:…", "schema": "IFC4" },
  "summary": {
    "specifications": 1,
    "passed": 0,
    "failed": 1,
    "notApplicable": 0,
    "unsupported": 0
  },
  "specifications": [
    {
      "identifier": "S1",
      "name": "Wände mit FireRating",
      "status": "FAIL",
      "applicability": { "matched": 12, "required": true },
      "requirements": [
        {
          "facet": "property",
          "status": "FAIL",
          "checked": 12,
          "failed": 2,
          "unsupported": 0,
          "elements": [
            {
              "globalId": "2O2Fr$t4X7Zf8NOew3FLOH",
              "status": "FAIL",
              "message": "Pset_WallCommon.FireRating fehlt."
            }
          ]
        }
      ]
    }
  ],
  "diagnostics": []
}
```

Regeln:

- `elements` wird pro Requirement nur für nicht erfüllte oder nicht unterstützte Fälle gefüllt; die Summen bleiben vollständig.
- GlobalIds werden aufsteigend sortiert.
- Diagnosen enthalten Code, Facet, Spezifikations-ID und eine kurze, nicht personenbezogene Meldung.
- Der Bericht enthält keine lokalen Dateipfade und keine Storage-Keys.
- Der Hash wird über kanonisch serialisiertes JSON gebildet.

## 6. Testmatrix

### 6.1 IDS-Audit

| Fall                               | Erwartung                                 |
| ---------------------------------- | ----------------------------------------- |
| Gültige IDS-1.0-Datei              | `VALID`, keine Diagnosen.                 |
| Falscher Namespace                 | `422`, XSD-Fehler mit Zeile/Spalte.       |
| Fehlendes `ids:info` oder `title`  | `422`, XSD-Fehler.                        |
| Leere `specifications`             | `422`.                                    |
| Unbekanntes Facet                  | `422`, kein Job.                          |
| Ungültige `ifcVersion`             | `422`.                                    |
| Ungültige Cardinality              | `422`.                                    |
| XSD-valide, aber ohne Requirements | `VALID` mit Warnung; kein stilles `PASS`. |
| Externe Entity / DTD               | Ablehnung; keine Netzwerkauflösung.       |

### 6.2 Fachliche Fälle

| Bereich        | Positive Fälle                               | Negative Fälle                                                 |
| -------------- | -------------------------------------------- | -------------------------------------------------------------- |
| Applicability  | required mit Treffern, optional ohne Treffer | required ohne Treffer, prohibited mit Treffer                  |
| Entity         | Klasse und `predefinedType`                  | falsche Klasse, falscher `predefinedType`                      |
| Attribute      | Name und Wert, Enumeration, Pattern          | Attribut fehlt, Wert falsch, falscher Typ                      |
| Property       | Pset/BaseName, Wert, `dataType`              | Property fehlt, Pset fehlt, Wert falsch, Datentyp falsch       |
| Vererbung      | Property am Typobjekt, Pset-Vererbung        | nur am falschen Objekt, falsche Vererbungsrichtung             |
| Classification | System/Wert, URI                             | System falsch, Wert falsch, URI falsch                         |
| Material       | direkt, Layer, Typobjekt                     | Material fehlt, falsches Material                              |
| PartOf         | jede der sechs Relationen, rekursiv          | falsche Relation, kein Containment                             |
| Restrictions   | Enumeration, Pattern, Bounds, Length         | Wert ausserhalb, falsche Länge, nicht unterstützte Restriction |
| IFC-Versionen  | IFC2X3, IFC4, IFC4X3_ADD2                    | Modellschema nicht in `ifcVersion`, unbekanntes Schema         |
| Einheiten      | mm/m, numerische Bounds                      | nicht umrechenbare Einheit → `UNSUPPORTED`                     |
| Determinismus  | zweimal gleicher Lauf                        | gleicher Hash und gleiche Sortierung                           |

### 6.3 Offizielle Testfälle

Die buildingSMART-IDS-Testfälle unter `Documentation/ImplementersDocumentation/TestCases` **sollen** als externe Fixtures verwendet werden; am 29.11.2026 ist dieser Schritt noch offen. Wichtig:

- Nicht jeder Testfall hat eine maschinenlesbare Erwartung.
- Erwartungen werden im Repository pro Fall dokumentiert.
- Ein Fall ohne dokumentierte Erwartung zählt nicht als bestanden.
- Die Testfälle werden nicht ungeprüft in das Produktverzeichnis kopiert; Lizenz und Herkunft werden festgehalten.

### 6.4 API, Queue und Sicherheit

| Test                                     | Erwartung                                     |
| ---------------------------------------- | --------------------------------------------- |
| Upload ohne Session                      | `401`.                                        |
| Upload ohne `ifc:coordinate`             | `403`.                                        |
| Fremdes Projekt / fremde IDS-ID          | `404`.                                        |
| Fremder Origin bei POST                  | `403`.                                        |
| Zu grosse Datei                          | `413`.                                        |
| Ungültiges XML                           | `422`, kein Queue-Job.                        |
| Doppelte `requestId` mit gleichem Inhalt | gleicher Lauf.                                |
| Doppelte `requestId` mit anderem Inhalt  | `409`.                                        |
| Abbruch eines laufenden Jobs             | `CANCELLED`, kein `COMPLETED`.                |
| Worker-Neustart                          | Lease/Retry wie bei den bestehenden Modi.     |
| XXE / externe Entity                     | keine Netzwerk- oder Dateiauflösung.          |
| Pfadmanipulation im Dateinamen           | Dateiname wird nur als Anzeigename verwendet. |

### 6.5 Leistung

Gemessen wird auf dem bestehenden Worker-Profil, nicht geschätzt:

- Referenzmodell: 100 MB IFC, 500 Requirements, 10 000 Objekte.
- Ziel: unter 5 Minuten, ohne Überschreitung des bestehenden Speicherlimits.
- Wenn das Ziel nicht erreicht wird, wird die Grenze dokumentiert und der Lauf abgelehnt, nicht stillschweigend verkürzt.

## 7. Abnahmekriterien

### 7.1 Technisch

- [x] Offizielles IDS-1.0-XSD lokal und ohne Netzwerk validiert (synthetische Tests).
- [ ] Alle sechs Facets mit positiven und negativen Fixtures belegt (positiv vorhanden; negative noch nicht für jedes Facet).
- [x] Enumeration, Pattern, Bounds und Length getestet; nicht unterstützte Restriction wird `UNSUPPORTED`.
- [x] Required/optional/prohibited auf Applicability und Requirements getestet.
- [ ] IFC2X3, IFC4 und IFC4X3_ADD2 getestet (aktuell IFC4).
- [ ] Vererbung, Typobjekte und Materiallayer getestet.
- [x] `UNSUPPORTED` wird nie als `PASS` gezählt.
- [x] Determinismus-Test bestanden.
- [x] XSD-Fehler nennen Zeile und Spalte (synthetischer Negativtest prüft die Fehlerliste).
- [ ] Upload-, Rechte-, Origin- und Idempotenzfälle bestanden.
- [x] Kein Netzwerkzugriff beim Audit und bei der Auswertung (lokaler Resolver, DTD/Entity-Sperre).
- [x] Engine- und Schema-Versionen im Bericht.

### 7.2 Fachlich

- [ ] Luca hat Testmatrix, Statusmodell und Formulierungen abgenommen.
- [ ] Keine privaten Projektmodelle im Repository.
- [ ] Die Wiki-Aussagen bleiben hinter dem Belegstand.
- [ ] «IDS-konform» und «zertifiziert» bleiben gesperrt.
- [ ] Ein reales Testmodell, falls nötig, wird ausserhalb des Repositories und nur mit Freigabe geprüft.

### 7.3 Rechtlich und betrieblich

- [x] Lizenz von `ifctester` geprüft; keine Laufzeitübernahme. Die Lizenz/Provenienz der gebündelten IDS-XSD ist in `schemas/SOURCE.md` dokumentiert.
- [x] Keine neuen Python-Abhängigkeiten; `lxml` und `ifcopenshell` sind bereits gepinnt.
- [x] Keine unnötigen Laufzeitabhängigkeiten im Worker.
- [ ] Migrationsplan für `ids_specs` und den Mode-Constraint ist reviewt.
- [ ] Rollback: neuer Mode und neue Tabelle bleiben additiv; bestehende CHECK-/BCF-Läufe werden nicht verändert.

## 8. Phasen

Die Grössen sind relativ, keine Kalenderzusage.

| Phase  | Inhalt                                                                                         | Ergebnis / Gate                                                                    |
| ------ | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **P0** | Spike: `ifctester==0.8.5` mit IfcOpenShell 0.8.5, Lizenz, offizielle Testfälle, Ergebnisdetail | **Entscheid getroffen:** eigener Evaluator; `ifctester` ist keine Laufzeitabhängigkeit. Offizielle Testfälle bleiben offen. |
| **P1** | IDS-Upload, XSD-Bundle, struktureller Lint, `ids_specs`, UI-Liste                              | **Offen:** Worker-Kern vorhanden; API/DB/UI noch nicht.                              |
| **P2** | Engine-Adapter, sechs Facets, Restrictions, Ergebnisformat, Fixtures                           | **Teilweise:** sechs Facets, Restrictions und synthetische Fixtures vorhanden; offizielle Fixtures/Abnahme offen. |
| **P3** | Queue-Modus `IDS`, Worker-Staging, API, Idempotenz, Audit                                      | Ende-zu-Ende-Lauf über API und Worker; Abbruch und Retry getestet.                 |
| **P4** | UI für Lauf und Ergebnis, Filter, Download                                                     | Ergebnis ohne falsche Grün-Darstellung; keine Authoring-Funktion.                  |
| **P5** | Härtung, Performance, Sicherheit, Doku, Claim-Review                                           | Abnahmekriterien erfüllt; Luca-Freigabe; Wiki aktualisiert.                        |
| **P6** | Optional: BCF-XML-3.0 für IDS-Findings                                                         | Nur nach MVP und separater Abnahme; keine «Pass»-Topics.                           |

**Reihenfolge:** P0 ist ein echtes Gate. Das Gate ist entschieden: eigener Evaluator. Der Worker-Kern aus P2 ist für den dokumentierten Umfang vorhanden; P1/P3/P4/P5 bleiben Produkt- und Abnahmeaufgaben. Die Testmatrix ist synthetisch und ersetzt weder die offiziellen buildingSMART-Testfälle noch Lucas fachliche Abnahme.

## 9. Risiken

| Risiko                                            | Wirkung                             | Gegenmassnahme                                                                           |
| ------------------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------- |
| Falsches `PASS` durch stilles Überspringen        | Falsche Freigabe, Vertrauensverlust | Fail-closed; `UNSUPPORTED` explizit; kein `PASS` ohne geprüfte Anforderung.              |
| Ungeprüfte Engine-Übernahme                       | Lizenz- oder Fail-open-Risiko        | P0-Gate; Entscheid eigener Evaluator; keine `ifctester`-Laufzeitabhängigkeit.            |
| Abhängigkeitskonflikt mit IfcOpenShell 0.8.5      | Worker instabil                     | Isolierter Spike, Constraints, `ifcopenshell==0.8.5` pinnen, keine ungeprüften Upgrades. |
| Property-Vererbung/Typobjekte falsch              | Falsche Ergebnisse                  | Synthetische Vererbungsfälle, Ergebnisse pro Objekt, Abnahme durch Luca.                 |
| Einheiten oder Datentypen falsch interpretiert    | Falsche Bounds/Values               | Einheiten-Fixtures; nicht sichere Fälle `UNSUPPORTED`.                                   |
| IDS-XSD-Eigenheit bei `partOf`                    | Falsche Relation                    | Beide Void/Fill-Relationen testen; XSD-Enum-Wert dokumentiert normalisieren.             |
| Grosse Modelle oder viele Requirements            | Timeout/Speicherdruck               | Bestehende Limits, Messung, klare Ablehnung statt stiller Teilprüfung.                   |
| Scope wächst zu Authoring/BCF/bSDD                | MVP wird nie fertig                 | Nicht-Ziele oben; BCF nur P6; bSDD und Authoring ausdrücklich ausschliessen.             |
| UI suggeriert Zertifizierung                      | Falsche Aussage                     | Feste Hinweise; Statuslegende; keine grüne Gesamtampel ohne geprüfte Teile.              |
| Wiki und Code driften                             | Falsche öffentliche Aussagen        | `wiki/openbim/` als Quelle; Claim-Review bei jedem Release; Status «offen» bis Abnahme.  |

## 10. Offene Entscheidungen

1. **Engine:** Entschieden: eigener Evaluator, `ifctester` ist keine Laufzeitabhängigkeit. Eine spätere Alternative wäre nur nach neuem Lizenz- und Fail-closed-Nachweis zulässig.
2. **BCF:** Bleibt BCF im MVP ausdrücklich aussen vor? Empfehlung: ja, P6.
3. **Offizielle Testfälle:** Welche Teilmenge wird vertraglich abgenommen, und wer dokumentiert die Erwartungen?
4. **Einheiten:** Welche Einheitenumrechnungen sind im MVP zwingend, welche werden `UNSUPPORTED`?
5. **Berechtigung:** Dürfen alle Projektmitglieder IDS hochladen, oder nur Koordinationsrollen? Empfehlung: dieselbe Regel wie bei IFC-Prüfungen.
6. **Abnahme:** Wer unterschreibt die fachliche Aussage «BauReady prüft IDS 1.0 im dokumentierten Umfang»? Vorgesehen ist Luca.

## 11. Quellen

- buildingSMART IDS 1.0: <https://www.buildingsmart.org/standards/bsi-standards/information-delivery-specification-ids/>
- IDS-Repository: <https://github.com/buildingSMART/IDS>
- IDS-1.0-XSD: <https://standards.buildingsmart.org/IDS/1.0/ids.xsd>
- IDS-Dokumentation, Restrictions: <https://github.com/buildingSMART/IDS/blob/v1.0.0/Documentation/restrictions.md>
- IDS-Dokumentation, Specifications und Cardinality: <https://github.com/buildingSMART/IDS/blob/v1.0.0/Documentation/specifications.md>
- IDS-Dokumentation, PartOf: <https://github.com/buildingSMART/IDS/blob/v1.0.0/Documentation/partof-facet.md>
- IDS-Testfälle: <https://github.com/buildingSMART/IDS/tree/development/Documentation/ImplementersDocumentation/TestCases>
- `ifctester` auf PyPI: <https://pypi.org/project/ifctester/>
- IfcOpenShell: <https://ifcopenshell.org/>
