---
layout: default
---

<!-- openbim-source-hash: 3f04a33a2bb28f4a -->

[← Zur Übersicht](./)

# IFC-Validierung

Stand: **29.11.2026**<br>
Dienst: **buildingSMART IFC Validation Service**<br>
BauReady-Status: **Teilweise: lokale Syntax-/Schema-Prüfung, nicht der volle Dienst**

## 1. Was der IFC Validation Service prüft

Der buildingSMART IFC Validation Service prüft eine IFC-Datei gegen die IFC-Norm. Nach den offiziellen Angaben umfasst die Prüfung:

1. **STEP-Syntax:** Ist die STEP-Physical-File-Struktur korrekt?
2. **IFC-Schema:** Entspricht die Datei einem aktuellen, nicht zurückgezogenen IFC-Schema, einschliesslich formaler Propositionen und Funktionen der EXPRESS-Sprache?
3. **Normative IFC-Regeln:** Werden weitere normative Regeln der IFC-Spezifikation eingehalten, z. B. Implementer Agreements und informelle Propositionen?

Zusätzlich werden **nicht-normative Industry Practices** geprüft. Diese erzeugen Warnungen, keine Ungültigkeit.

## 2. Was der Dienst nicht prüft

- **Keine Projekt-, nationale oder organisationsspezifischen Regeln.** Genau hier setzt IDS an.
- **Keine Geometrie-Visualisierung.** Der Dienst zeigt keine 3D-Ansicht und ist kein Viewer.
- **Keine fachliche Freigabe.** Eine valide Datei kann fachlich falsch sein.
- **Keine Zertifizierung.** Ein bestandener Lauf ist kein Zertifikat. Der Dienst liefert Metriken, die in das buildingSMART-Softwarezertifizierungsprogramm einfliessen können; das ist ein separater Prozess.

## 3. Grenzen und Datenschutz

- Maximale Dateigrösse: **250 MB**.
- Für grössere Dateien: lokale Installation, Enterprise-Paket oder direkte Prüfung durch buildingSMART.
- Der Dienst ist **open source** und lokal installierbar.
- Die gehostete Variante läuft in Azure (Amsterdam/Dublin); Dateien werden nach 90 Tagen archiviert und nach 180 Tagen gelöscht.
- **Keine automatischen Uploads privater Modelle.** Ein Upload muss ausdrücklich entschieden und dokumentiert werden.

## 4. BauReady-Stand

### 4.1 Was BauReady lokal macht

- `ifcopenshell.open(...)` öffnet die Datei. Ein Syntaxfehler führt zu `IFC_PARSE_FAILED`.
- `_validate_schema` ruft `ifcopenshell.validate.validate(..., express_rules=False)` auf.
- Die Ausgabeprüfung kontrolliert zusätzlich GlobalIds, IFC-Klassen, Weltmatrizen, Geometrie und Kontrollpunkte.
- `COMPLETED` bedeutet technische Fertigstellung, nicht normative IFC-Konformität.

### 4.2 Was fehlt

- **EXPRESS-Regeln:** `express_rules=False` schaltet die formalen Regeln der EXPRESS-Sprache ab.
- **Normative IFC-Regeln:** Implementer Agreements und informelle Propositionen werden nicht im Umfang des offiziellen Dienstes geprüft.
- **Industry Practices:** Keine Warnungen für übliche, aber nicht normative Praktiken.
- **Offizieller Bericht:** Kein Bericht mit den Prüfkategorien des buildingSMART-Dienstes.
- **Unabhängige Gegenprüfung:** Keine automatische Validierung durch den offiziellen Dienst.

### 4.3 Einordnung

BauReady macht eine **lokale technische Ausgabeprüfung**. Das ist für die eigene IFC-Erzeugung sinnvoll und wichtig, aber es ist **nicht** der buildingSMART IFC Validation Service. Die Bezeichnung «IFC-validiert» ohne Zusatz wäre irreführend.

## 5. Validierung, IDS und Zertifizierung

| Begriff                       | Frage                                                          | BauReady                       |
| ----------------------------- | -------------------------------------------------------------- | ------------------------------ |
| **Parsen**                    | Lässt sich die Datei öffnen?                                   | Ja                             |
| **Schema-Validierung**        | Entspricht sie dem deklarierten Schema?                        | Teilweise, ohne EXPRESS-Regeln |
| **Normative IFC-Validierung** | Entspricht sie Syntax, Schema und normativen Regeln?           | Nein, nicht im vollen Umfang   |
| **IDS-Check**                 | Erfüllt sie die projektspezifischen Informationsanforderungen? | Nein                           |
| **Zertifizierung**            | Hat die Software das buildingSMART-Verfahren bestanden?        | Nein                           |

## 6. Empfohlener Umgang

1. **Lokal prüfen:** Wenn möglich, den open-source Validator lokal betreiben; keine privaten Modelle hochladen.
2. **Opt-in-Upload:** Nur mit ausdrücklicher Freigabe und dokumentierter Datenklassifikation.
3. **Bericht speichern:** Prüfart, Regelversion, Datum, Datei-Hash und Ergebnis festhalten.
4. **Nicht überinterpretieren:** Ein grüner Lauf ist keine fachliche Freigabe und keine IDS-Prüfung.
5. **Mit IDS kombinieren:** IFC-Validierung prüft die Struktur; IDS prüft die Informationsanforderung.

## 7. Abnahmekriterien für eine spätere Integration

- Bekannte gute und bekannte schlechte IFC-Fixtures werden korrekt unterschieden.
- Die Prüfarten (Syntax, Schema, normative Regeln, Industry Practices) sind im Bericht getrennt.
- Ein nicht durchgeführter Test wird als «nicht geprüft» ausgewiesen, nicht als «bestanden».
- Private Modelle werden ohne Opt-in nicht hochgeladen.
- Der Bericht enthält Datei-Hash, Validator-Version und Datum.
- Ein Vergleich mit dem offiziellen Dienst ist dokumentiert, aber nicht als Zertifizierung ausgegeben.

## 8. Zulässige und unzulässige Aussagen

**Zulässig:**

- «BauReady prüft die eigene IFC-Ausgabedatei lokal auf Syntax und Schema.»
- «BauReady führt keine vollständige normative IFC-Validierung durch.»
- «Für eine belastbare IFC-Konformitätsprüfung ist der buildingSMART Validation Service oder eine gleichwertige lokale Installation erforderlich.»

**Unzulässig:**

- «BauReady ist IFC-validiert.»
- «BauReady ist buildingSMART-zertifiziert.»
- «Eine lokale Schema-Prüfung ersetzt IDS.»

## 9. Quellen

- buildingSMART IFC Validation Service: <https://www.buildingsmart.org/users/services/validation-service/>
- Validator-Repository: <https://github.com/buildingSMART/validate>
- IDS: <https://www.buildingsmart.org/standards/bsi-standards/information-delivery-specification-ids/>
- BauReady-Code: `apps/ifc_worker/bauready_ifc/engine.py`, Abschnitt `_validate_schema`
