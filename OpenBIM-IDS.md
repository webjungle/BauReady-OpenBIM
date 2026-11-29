---
layout: default
---

<!-- openbim-source-hash: 3f04a33a2bb28f4a -->

[← Zur Übersicht](./)

# IDS 1.0

Stand: **29.11.2026**<br>
Normbasis: **buildingSMART Information Delivery Specification 1.0**, offizieller Standard seit **01.06.2024**<br>
BauReady-Status: **Offen, keine Implementierung**

## 1. Was IDS ist

IDS (Information Delivery Specification) ist ein buildingSMART-Standard, um **Informationsanforderungen maschinenlesbar** zu beschreiben. Eine IDS-Datei sagt zum Beispiel:

> Alle Wände müssen im Property Set `Pset_WallCommon` die Eigenschaft `FireRating` mit einem der Werte `REI30`, `REI60` oder `REI90` enthalten.

Ein IDS-fähiges Werkzeug kann diese Anforderung automatisch gegen ein IFC-Modell prüfen und pro Objekt melden, ob die Anforderung erfüllt ist.

IDS ist **kein Geometriestandard**. Der Standard deckt alphanumerische Informationen ab: Objekte, Klassifikationen, Materialien, Eigenschaften und Werte. Geometrie, Lage oder Kollisionen sind nicht Teil von IDS.

## 2. Aufbau einer IDS-Datei

IDS 1.0 ist XML und wird durch ein XSD validiert. Die wesentlichen Teile:

| Teil                 | Bedeutung                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------- |
| `ids:info`           | Titel, Version, Autor und Datum der Spezifikation.                                             |
| `ids:specifications` | Eine oder mehrere Anforderungen.                                                               |
| `ids:applicability`  | Auf welche Objekte die Anforderung angewendet wird, z. B. `IFCWALL`.                           |
| `ids:requirements`   | Was für diese Objekte gelten muss, z. B. eine Property, eine Klassifikation oder ein Material. |
| `ids:classification` | Kann eine Klassifikation inkl. System und URI verlangen.                                       |
| `ids:property`       | Kann Property Set, Base Name, Datentyp, Wert und URI verlangen.                                |
| `ids:material`       | Kann Materialnamen, Codes oder URIs verlangen.                                                 |

IDS kann Bedingungen kombinieren und mit `cardinality` steuern, ob eine Anforderung zwingend, optional oder verboten ist. Die genaue Auswertung ist implementierungsrelevant; ein Tool muss die IDS-Datei zuerst gegen das XSD prüfen und dann die Spezifikationen auswerten.

## 3. IDS-Prüfung ist nicht IDS-Audit

Das wird oft verwechselt:

- **IDS-Audit:** Ist die IDS-Datei selbst korrekt nach IDS 1.0 strukturiert? Das prüft das XSD und ggf. eine Authoring-Software.
- **IDS-Check:** Erfüllt ein IFC-Modell die in der IDS-Datei formulierten Anforderungen? Das prüft ein IDS-fähiges Werkzeug gegen das Modell.

Ein gültiges IDS-XSD sagt **nichts** darüber aus, ob ein Modell die Anforderung erfüllt. Ein bestandener Modellcheck sagt **nichts** darüber aus, ob die IDS-Datei semantisch sinnvoll ist.

## 4. Was IDS nicht leistet

- **Keine Geometrieprüfung.** Abstände, Durchdringungen, Flächen und Lage sind nicht Teil von IDS.
- **Keine Projektprozessführung.** IDS ersetzt keine EIR, keinen BEP und keine Freigabe.
- **Keine automatische Projektdokumentation.** IDS beschreibt Anforderungen; wer sie warum stellt, bleibt Projektverantwortung.
- **Keine Zertifizierung.** Ein Tool ist nicht «IDS-zertifiziert», nur weil es die Softwareliste erwähnt.
- **Keine vollständige LOIN-Abdeckung.** LOIN umfasst auch geometrische und organisatorische Aspekte; IDS deckt nur den alphanumerischen Teil ab.

## 5. Die IDS-Softwareliste

buildingSMART führt eine Liste von IDS-Softwareintegrationen. Wichtig:

- Die Einträge werden **von den Anbietern selbst gepflegt**.
- buildingSMART **prüft die Angaben nicht**.
- Es ist **keine Zertifizierungsliste**.
- Die Liste unterscheidet unter anderem «IDS 1.0 authoring» und «IDS 1.0 IFC check».

Für BauReady bedeutet das: Ein Eintrag in dieser Liste wäre **kein** Nachweis. Der Nachweis entsteht nur durch eigene Tests mit offiziellen IDS-/IFC-Fixtures und einer nachvollziehbaren Ergebnisdokumentation.

## 6. BauReady-Stand

Im Arbeitsbaum vom 29.11.2026 gibt es:

- einen IDS-Worker-Kern unter `apps/ifc_worker/bauready_ifc/ids/`,
- einen lokalen IDS-1.0-XSD-Audit mit gebündelten Schemas,
- einen Parser für Applicability und Requirements,
- einen IFC-Evaluator für die sechs IDS-Facets und die dokumentierten Restrictions,
- einen deterministischen JSON-Bericht und die CLI-Operation `IDS`,
- synthetische IFC4/IDS-Tests; keine offiziellen buildingSMART-Testfälle und keine API/Queue/DB/UI.

Die IFC-Basis ist vorhanden: IfcOpenShell 0.8.5, Zugriff auf Entitäten, Properties, Klassifikationen und Materialien. Der Worker-Kern ist ein belegbarer Zwischenstand, aber **kein Produktpfad**.

**BauReady ist heute nicht IDS-konform und führt noch keine IDS-Prüfung als Produktfunktion durch.** Der Worker-Kern allein ist kein Implementierungsnachweis für Konformität.

## 7. Minimaler IDS-Checker für BauReady

Ein erster, ehrlicher Umfang wäre:

1. **IDS lesen und auditieren:** XML gegen IDS-1.0-XSD prüfen; Fehler klar melden.
2. **Spezifikationen kompilieren:** Applicability und Requirements in eine interne, testbare Struktur übersetzen.
3. **IFC auswerten:** Entitäten, Property Sets, Base Names, Werte, Klassifikationen und Materialien lesen; Vererbung und Typobjekte berücksichtigen.
4. **Ergebnis pro Objekt und Spezifikation:** `PASS`, `FAIL`, `NOT_APPLICABLE`, `UNSUPPORTED`.
5. **Bericht:** JSON mit IDS-Hash, IFC-Hash, Engine-Version, Spezifikations-ID, Objekt-GlobalId und Begründung.
6. **Optional BCF:** Für FAIL-Topics BCF-XML 3.0 erzeugen; keine falschen «Pass»-Topics.
7. **Grenzen sichtbar machen:** Nicht unterstützte Facets oder IFC-Versionen werden **nie** als bestanden gewertet.

### 7.1 Warum «Unsupported» wichtig ist

Ein IDS-Checker, der einen nicht unterstützten Facet stillschweigend überspringt, liefert ein falsches Grün. Das ist fachlich gefährlicher als ein ehrliches «nicht geprüft». BauReady sollte fail-closed arbeiten:

- unbekannter Facet → `UNSUPPORTED`,
- fehlende Property → `FAIL`,
- nicht anwendbare Spezifikation → `NOT_APPLICABLE`,
- nur vollständig geprüfte und erfüllte Anforderung → `PASS`.

## 8. Abnahmekriterien

- **Offizielle Tests:** Eine repräsentative Teilmenge der buildingSMART-IDS-Testsuite bestehen.
- **Synthetische Fixtures:** IFC2X3, IFC4, IFC4.3; required/optional/prohibited; Property fehlt, Wert falsch, Wert richtig; Klassifikation; Material; Vererbung; Typobjekt.
- **Negativtests:** Unsupported Facet, unbekannte IFC-Version, fehlende Property, falscher Datentyp.
- **Determinismus:** Gleiche IDS + gleiches IFC + gleiche Engine = gleicher Bericht und Hash.
- **Keine falschen Positive:** Jeder `PASS` ist auf eine tatsächlich geprüfte Anforderung zurückführbar.
- **Fremdabnahme:** Ein von Luca freigegebenes reales Testmodell, ausserhalb des Repositories; keine privaten Modelle im Testbestand.

## 9. Zulässige und unzulässige Aussagen

**Zulässig:**

- «BauReady kann IDS 1.0 als externe Anforderung prüfen» — **erst nach Implementierung und Abnahme**.
- «BauReady meldet nicht unterstützte IDS-Facets ausdrücklich als nicht geprüft.»

**Unzulässig heute:**

- «BauReady ist IDS-konform.»
- «BauReady validiert IDS.»
- «BauReady ist in der IDS-Softwareliste» — ein Listeneintrag wäre kein Nachweis.
- «IDS ersetzt die IFC-Validierung.»

## 10. MVP-Plan

Der konkrete, noch nicht implementierte MVP-Plan steht auf [IDS-1.0-MVP](OpenBIM-IDS-MVP.md). Er beschreibt den fachlichen Umfang, die Engine-Entscheidung, die Queue- und API-Integration, die Testmatrix und die Abnahmegrenzen. Der Plan ist kein Implementierungsnachweis; bis zur Abnahme bleibt der Status **offen**.

## 11. Quellen

- buildingSMART IDS: <https://www.buildingsmart.org/standards/bsi-standards/information-delivery-specification-ids/>
- IDS-Repository und XSD: <https://github.com/buildingSMART/IDS>
- IDS-Softwareliste: <https://technical.buildingsmart.org/ids-software-implementations/>
- bSDD-Referenzen in IDS/IFC: <https://technical.buildingsmart.org/services/bsdd/referencing-bsdd-in-ids-and-ifc/>
