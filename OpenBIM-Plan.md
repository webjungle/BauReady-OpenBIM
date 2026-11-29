---
layout: default
---

<!-- openbim-source-hash: 3f04a33a2bb28f4a -->

[← Zur Übersicht](./)

# Open-BIM-Standards: Plan und BauReady-Abgleich

Stand: **29.11.2026**<br>
Status: **Plan und Analyse. IDS-Worker-Kern implementiert; API/Queue/DB/UI, offizielle Testfälle und fachliche Abnahme offen. Keine Migration, kein Deployment, keine Konformitätserklärung.**<br>
Grundlage: Arbeitsbaum `docs/sbb-ifc-einbauplan`, BauReady-Code und die auf [Quellen](OpenBIM-Quellen.md) genannten offiziellen Dokumente.

## 1. Auftrag

Geprüft wird, ob BauReady die in der Aufgabe genannten Open-BIM-Standards bereits sauber berücksichtigt:

- IFC und die buildingSMART-/ISO-Grundlagen,
- IDS 1.0 und die IDS-Softwareliste,
- BCF 3.0,
- den buildingSMART IFC Validation Service,
- bSDD,
- die Schweizer Seiten von IDC und openbim.ch,
- die Einordnung in ISO 19650, LOIN und CDE.

Das Ergebnis ist **kein Zertifizierungsaudit**. Es ist eine belegbasierte Standortbestimmung mit klaren Grenzen.

## 2. Kurzresultat

| Frage                                    | Antwort                                                                                                                                                                                            |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Haben wir alles sauber berücksichtigt?   | **Nein.** IFC und BCF sind in einer Teilmenge belegt; IDS ist als Worker-Kern vorhanden, aber nicht als Produktpfad; bSDD, BCF API, offizieller IFC-Validator, MVD und eine vollständige ISO-19650-CDE fehlen. |
| Weichen wir von Standards ab?            | **Teilweise.** Es gibt bewusste Begrenzungen (z. B. keine Alignment-Geometrie) und echte Lücken (z. B. kein IDS-Produktpfad). Das ist nicht dasselbe.                                                 |
| Können wir «Open-BIM-konform» sagen?     | **Nein.** Diese Aussage wäre zu breit. Zulässig sind enge, belegte Sätze wie «BauReady exportiert BCF-XML 3.0» oder «BauReady liest IFC4.3 für Vorschau und Kollision mit dokumentierten Sperren». |
| Was ist der grösste fachliche Hebel?     | **IDS 1.0.** Ohne IDS gibt es keine maschinenlesbare Prüfung der Informationsanforderungen, obwohl BauReady die IFC-Basis bereits hat.                                                             |
| Was ist der grösste Infrastruktur-Hebel? | **IFC 4.3 Alignment/LinearPlacement.** Gerade im Schweizer Infrastruktur- und Tunnelbau sind lineare Trassen und Achsen relevant; der sichere Schreibpfad blockiert sie heute.                     |
| Was ist der grösste Organisations-Hebel? | **ISO-19650-CDE-Metadaten und Zustände.** Die Projektablage hat Rechte, Revisionen und Audit, aber keine formalen Status-/Suitability- und Klassifikationsmetadaten.                               |

## 3. Ausgangslage im Code

Die folgenden Punkte sind am 29.11.2026 im Arbeitsbaum belegt. Sie sind **technische Beobachtungen**, keine Zusage für Produktionsmodelle.

### 3.1 IFC

- `apps/ifc_worker/requirements.lock` pinnt `ifcopenshell==0.8.5`, `numpy`, `shapely`, `cadquery-ocp` und `lxml`.
- `apps/ifc_worker/bauready_ifc/engine.py` definiert:
  - `SUPPORTED_SCHEMAS = {"IFC2X3", "IFC4", "IFC4X3_ADD2"}` für den Schreibpfad,
  - `SUPPORTED_CHECK_SCHEMAS` zusätzlich mit `IFC4X1`, `IFC4X2`, `IFC4X3`, `IFC4X3_TC1`, `IFC4X3_ADD1` für den Lesepfad.
- `docs/ifc-coordination/capability-matrix.json` dokumentiert die unterstützten und blockierten Platzierungsfälle.
- `docs/ifc-coordination/architecture.md` beschreibt die Grenze: lokale Placements, Translation, Z-Rotation, Meter/Millimeter; Grid-/Linear-/Alignment-Fälle, Spiegelung, Tilt, unbekannte Skalierung und ungeklärte CRS werden blockiert.
- Der Schreibpfad ist bewusst enger als der Lesepfad. Das ist eine Sicherheitsentscheidung, keine automatische Schema-Migration.

### 3.2 BCF

- `apps/ifc_worker/bauready_ifc/bcf.py` schreibt `bcf.version` mit `VersionId="3.0"`, `project.bcfp`, `extensions.xml`, je Topic `markup.bcf`, Viewpoint und PNG.
- Die XML-Dateien werden mit `lxml` gegen die mitgelieferten offiziellen BCF-3.0-XSD geprüft (`packages/ifc-coordination/schemas/bcf3`).
- Der Export enthält Topics, Kommentare, Kamera, Auswahl, Sichtbarkeit, Komponentenfarben, Messlinie, eine begrenzende Schnittebene und einen geometriebasierten Snapshot.
- Es gibt **keinen BCF-Import**, keine BCF-API und keine OpenCDE-Foundation-API.
- `docs/ifc-coordination/clash-checks.md` und `docs/ifc-coordination/studies-and-library.md` belegen den Export und grenzen ihn ausdrücklich von Fremdprogramm-Import und Revit-Abnahme ab.

### 3.3 IFC-Validierung

- `_validate_schema` in `engine.py` ruft `ifcopenshell.validate.validate(..., express_rules=False)` auf.
- Das ist eine lokale Syntax-/Schema-Grundprüfung, nicht der vollständige normative Regelumfang des buildingSMART Validation Service.
- Der Validator wird für die eigene Ausgabedatei und die technische Freigabe verwendet; er ist kein Projektregel-Validator und keine Zertifizierung.

### 3.4 IDS, bSDD und CDE

- Der IDS-Worker-Kern liegt unter `apps/ifc_worker/bauready_ifc/ids/`: lokales XSD-Bundle, Parser, sechs Facets, fail-closed Status und deterministischer JSON-Bericht.
- Die CLI-Operation `IDS` verarbeitet eine Request-Datei und schreibt ein `IDS_RESULT`-JSON-Artefakt. Queue-Modus, API, Datenbanktabellen und UI fehlen noch.
- Es gibt weiterhin keine gepflegten `.ids`-Projektdateien im Arbeitsbaum; die Tests erzeugen synthetische IDS-Dokumente und ein synthetisches IFC4-Modell.
- Es gibt keine Treffer für `bSDD`, `opencde`, `BCF-API` oder `BCF API` im geprüften Anwendungscode. `IfcClassification`/`IfcClassificationReference` werden im IDS-Checker gelesen, aber nicht als bSDD-Resolver verwendet.
- Die Projektablage unter `docs/ifc-coordination/studies-and-library.md` bietet Ordner, feste Revisionen, Hashes, Rechte, Gastzugänge, Kommentare, Freigaben und Audit.
- Eine formale ISO-19650-CDE mit Status/Suitability, Revisions- und Klassifikationsmetadaten, WIP-/Shared-/Published-/Archived-Zuständen und dokumentierten Übergängen ist daraus nicht ableitbar.

## 4. Methode und Quellengrenzen

### 4.1 Vorgehen

1. **Code-Ist-Stand** in IFC-Worker, BCF-Export, Validierung und Projektablage prüfen.
2. **Normative Anforderungen** aus offiziellen buildingSMART-Seiten und ISO-Katalogen erfassen.
3. **Schweizer Praxisquellen** (IDC, openbim.ch) einordnen, aber nicht als Norm behandeln.
4. **Abweichung, Begrenzung und Lücke** getrennt bewerten.
5. **Roadmap** nur mit prüfbaren Abnahmekriterien formulieren.

### 4.2 Grenzen

- Die ISO-Volltexte (insbesondere ISO 19650-1/-2, ISO 16739-1, ISO 7817-1) wurden **nicht** gekauft oder vollständig gelesen. Die Einordnung stützt sich auf offizielle ISO-Abstracts, nationale Anhänge und öffentliche Zusammenfassungen.
- Die IDC-Seiten `open-bim-standards`, `warum-open-bim`, `bim-workflow` liefern per Web-Abruf überwiegend Navigation. Verwendet wurde die PDF-Modellierungsempfehlung V1.1 für ArchiCAD sowie die IDC-/openbim.ch-Über-seiten.
- Es wurden **keine echten Projektmodelle** gelesen, kopiert oder getestet. Alle Aussagen zur Laufzeit oder Geometrie bleiben synthetisch bzw. dokumentationsbasiert.
- Für den IDS-Worker-Kern wurden am 29.11.2026 gezielte synthetische Python-Tests ausgeführt. Es wurden **keine Browserabläufe, Builds oder nativen Abnahmen** für diesen Auftrag ausgeführt. Die bestehenden Nachweise in `docs/ifc-coordination/` bleiben datierte technische Nachweise, keine neue Abnahme.
- Die Veröffentlichung erfolgt als statische GitHub-Pages-Site. Das GitHub-Wiki wird wegen der Free-Plan-Grenze für private Repositories nicht verwendet.

## 5. Standard-Matrix

| Standard / Dienst                | Version / Status                                     | Was er regelt                                                              | BauReady heute                                                                                            | Einordnung                       |
| -------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------- |
| **IFC**                          | IFC 4.3.2.0; ISO 16739-1:2024                        | Offenes Datenschema für Bauwerksinformationen                              | Liest IFC2X3/IFC4/IFC4X1/IFC4X2/IFC4X3-Varianten; schreibt IFC2X3/IFC4/IFC4X3_ADD2 mit lokalen Placements | **Teilweise**                    |
| **IDS**                          | 1.0, offizieller Standard seit 01.06.2024            | Maschinenlesbare Informationsanforderungen und IFC-Prüfung                 | Worker-Kern: XSD-Audit, sechs Facets, JSON; API/Queue/DB/UI offen                                       | **Teilweise**                    |
| **BCF-XML**                      | 3.0                                                  | Dateibasierter Austausch von Issues, Viewpoints, Kommentaren und Snapshots | Export, XSD-validiert                                                                                     | **Teilweise**                    |
| **BCF API**                      | 3.0, OpenCDE-Foundation-API                          | REST-/JSON-Austausch von BCF-Issues zwischen Anwendungen                   | Keine Implementierung                                                                                     | **Offen**                        |
| **bSDD**                         | Service, keine Norm                                  | Datenwörterbuch mit Klassen-/Property-Definitionen und URIs                | Keine Anbindung                                                                                           | **Offen**                        |
| **IFC Validation Service**       | buildingSMART, open source                           | STEP-Syntax, IFC-Schema, normative IFC-Regeln; keine Projektregeln         | Lokale IfcOpenShell-Prüfung, `express_rules=False`                                                        | **Teilweise**                    |
| **ISO 19650-1/-2**               | 2018; Teil 1 2024 bestätigt; Überarbeitung in Arbeit | Informationsmanagement und CDE-Prozesse                                    | Projektablage, Revisionen, Rechte, Audit; keine formalen CDE-Metadaten/Zustände                           | **Teilweise, nicht CDE-konform** |
| **ISO 7817-1 / LOIN**            | 2024, ersetzt EN 17412-1:2020                        | Level of Information Need                                                  | Keine LOIN-Modellierung; IDS könnte alphanumerische Teile abdecken                                        | **Offen**                        |
| **ISO 29481 / IDM**              | IDM-Reihe                                            | Informationslieferungsprozess und Austauschanforderungen                   | Keine IDM-/Exchange-Requirement-Modellierung                                                              | **Offen**                        |
| **MVD**                          | IFC4 Reference View, IFC4.3 Alignment View u. a.     | Anwendungsspezifische Teilmenge eines IFC-Schemas                          | Keine MVD-Zertifizierung; Alignment blockiert                                                             | **Offen**                        |
| **buildingSMART-Zertifizierung** | IFC-/Software-Zertifizierung                         | Formaler Nachweis gegenüber buildingSMART                                  | Keine Zertifizierung                                                                                      | **Nicht belegt**                 |

Die Details stehen auf den verlinkten Standardseiten.

## 6. Abweichung, Begrenzung oder Lücke?

Diese Unterscheidung ist zentral, weil sie verhindert, dass jede fehlende Funktion als «Standardverstoss» und jede Sperre als «Konformität» verkauft wird.

| Fall                    | Bewertung                                                                                                                                                  | Beispiel                                                                               |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **Bewusste Begrenzung** | Kein Standardverstoss, aber eine mögliche Projektlücke. Die Grenze ist dokumentiert und der Code verweigert den Fall, statt falsche Geometrie zu erzeugen. | IFC4.3-Alignment, Grid-/LinearPlacement, Spiegelung, ungeklärte CRS.                   |
| **Teilfähigkeit**       | Ein Teil des Standards ist implementiert und belegt; der Rest ist offen.                                                                                   | IFC lesen/schreiben, BCF-XML-Export, lokale IFC-Schema-Prüfung.                        |
| **Echte Lücke**         | Der Standard wird für die BauReady-Zielaufgabe benötigt, ist aber nicht oder nur als Worker-Kern implementiert.                                            | IDS-Produktpfad, bSDD-Referenzen, BCF-Import/API, CDE-Metadaten.                       |
| **Falsche Aussage**     | Eine Konformität wird behauptet, obwohl der Nachweis fehlt.                                                                                                | «BauReady ist Open-BIM-konform», «IFC-zertifiziert», «IDS-konform», «BCF-API-konform». |

### 6.1 Bewusste Begrenzungen

- **Nur lokale Placements im Schreibpfad.** Das verhindert falsche Ergebnisse bei Grid-, Linear- und Alignment-Fällen, deckt aber IFC4.3-Infrastruktur nicht ab.
- **Keine automatische Schema-Migration.** IFC2X3/IFC4/IFC4X3_ADD2 werden native gelesen/geschrieben; keine stillschweigende Umbenennung.
- **Keine automatische CRS-Transformation.** Fremde CRS werden ohne explizit konfigurierte Projektionsengine blockiert.
- **Keine IFC-Bytes im BCF.** BCF referenziert Modelle, kopiert sie aber nicht; das ist normgerecht und datenschutzfreundlich.

### 6.2 Echte Lücken

- **IDS:** Worker-Kern vorhanden, aber keine API/Queue/DB/UI, keine offiziellen Testfälle, keine BCF-Verknüpfung und keine fachliche Abnahme.
- **bSDD:** keine URI-Auflösung, keine Klassifikationserhaltung, keine IDS-`uri`-Unterstützung.
- **BCF-Import/API:** kein Rückkanal, keine Zusammenarbeit in Echtzeit, keine OpenCDE-Anbindung.
- **Offizieller IFC-Validator:** keine STEP-/Normregel-Prüfung im Umfang des Validation Service.
- **CDE:** keine Status-/Suitability-Metadaten, keine Klassifikationsangabe, keine formalen Zustandswechsel.
- **MVD/Zertifizierung:** keine buildingSMART-Zertifizierung.

## 7. Zielbild: BauReady OpenBIM Profile 1.0

Das Profil ist ein **Produktversprechen mit Grenzen**, keine Zertifizierung. Es beschreibt, welche openBIM-Aufgaben BauReady für die Schweizer Infrastruktur- und Tunnelbaupraxis zuverlässig abdecken will.

### 7.1 Im Profil 1.0 enthalten

1. **IFC lesen:** IFC2X3, IFC4 und IFC4.3-Varianten für Vorschau und Kollision, mit sichtbaren Sperren.
2. **IFC schreiben:** IFC2X3/IFC4/IFC4X3_ADD2 mit lokalen Placements, kontrollierter Georeferenzierung und unveränderten GlobalIds.
3. **IDS 1.0 prüfen:** externe `.ids`-Dateien gegen IFC-Modelle prüfen; Ergebnis pro Specification mit Pass/Fail/Not Applicable/Unsupported.
4. **IFC validieren:** lokaler Validierungsbericht mit klarer Trennung von Syntax, Schema, normativen Regeln und nicht geprüften Projektregeln.
5. **BCF-XML 3.0 austauschen:** Export **und Import** von Topics, Kommentaren, Viewpoints und Snapshots.
6. **bSDD lesen:** URIs auflösen, Definitionen anzeigen, Klassifikationen beim IFC-Import/Export erhalten.
7. **CDE-Metadaten:** eindeutige Container-ID, Status/Suitability, Revision, Klassifikation, Zustandswechsel und Audit.

### 7.2 Nicht im Profil 1.0

- vollständige IFC4.3-Alignment-Geometrie,
- BCF API/OpenCDE,
- bSDD-Authoring oder Hosting,
- buildingSMART-Zertifizierung,
- vollständige ISO-19650-Prozessberatung,
- automatische Projektregeln ohne IDS.

Diese Punkte bleiben bewusst ausserhalb, bis ein Projekt sie ausdrücklich verlangt und die Abnahme gesichert ist.

## 8. Roadmap

Die Reihenfolge folgt dem Nutzen und der Abhängigkeit, nicht der Standardschönheit. **P1 ist der grösste fachliche Hebel**, **P6 der grösste Infrastruktur-Hebel**.

| Phase  | Ziel                        | Ergebnis                                                                                               | Abnahme                                                                                                                    | Aufwand |
| ------ | --------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- | ------- |
| **P0** | Aussagen und Profil sichern | Diese Wiki, Claim-Register, Testmatrix, Verantwortliche                                                | Jede Aussage hat Status und Beleg; keine pauschale Konformität                                                             | S       |
| **P1** | IDS 1.0 prüfen              | IDS-Parser, XSD-Audit, IFC-Evaluator, JSON-Bericht, optionale BCF-Topics                               | Offizielle IDS-Testsuite-Teilmenge, synthetische IFC/IDS-Paare, deterministische Ergebnisse, «Unsupported» wird nie «Pass» | L       |
| **P2** | IFC-Validierungsbericht     | Lokaler Lauf des offiziellen Open-Source-Validators oder opt-in Upload; Bericht mit Prüfarten          | Bekannte gute/schlechte IFCs, klare Fehlermeldungen, kein automatischer Upload privater Modelle                            | M       |
| **P3** | BCF-Rückkanal               | Import von BCF-XML 3.0; Mapping auf Findings; Export erhält GUIDs/Status/Kommentare                    | Round-Trip-Test, Fremdprogramm-Import durch Luca, keine Datenverluste                                                      | M       |
| **P4** | bSDD lesen                  | Resolver/Cache, URI-Anzeige, Erhaltung von `IfcClassification`/`IfcClassificationReference`, IDS-`uri` | Bekannte bSDD-URIs, Offline-Verhalten, unbekannte URI = Warnung                                                            | M       |
| **P5** | CDE-Metadaten               | Container-ID, Status/Suitability, Revision, Klassifikation, Zustandswechsel, Audit                     | Zustandsautomat, Rollen, konfigurierbare Code-Listen, keine UK-Hardcodierung                                               | L       |
| **P6** | IFC4.3-Infrastruktur        | LinearPlacement-/Alignment-Resolver, kontrollierte Geometrie                                           | Synthetische Achsenmodelle plus freigegebenes reales Testmodell; keine falsche Geometrie                                   | XL      |
| **P7** | BCF API/OpenCDE             | REST-/JSON-API, Foundation API, Auth, Events                                                           | Zwei Clients, Fremdsystem, Reconnect, Berechtigungen                                                                       | L       |
| **P8** | Zertifizierung/MVD          | Entscheid und externe Abnahme                                                                          | Nur wenn Ausschreibung oder Markt es verlangt                                                                              | X       |

### 8.1 Warum diese Reihenfolge?

- **P1 vor P6:** IDS ist mit der vorhandenen IFC-Basis und IfcOpenShell deutlich näher am Nutzen als ein vollständiger Alignment-Resolver.
- **P2 vor P3:** Ohne belastbare IFC-Basis sind BCF-Topics nur hübsche Nachrichten ohne Substanz.
- **P3 vor P5:** BCF schliesst die Koordinationsschleife; CDE-Metadaten sind ein grösserer Produktumbau.
- **P5 vor P7:** Eine BCF-API ohne CDE-Metadaten und Rechtekonzept wäre eine technische Demo, kein Produkt.
- **P6 nur mit echtem Bedarf:** Alignment ist fachlich anspruchsvoll und ohne freigegebenes Testmodell nicht seriös abnehmbar.
- **P8 zuletzt:** Zertifizierung ist ein organisatorischer Prozess, kein Feature.

## 9. Prüf- und Abnahmekonzept

Gemäss `AGENTS.md` bleiben Testreihen und fachliche Abnahme bei Luca. Dieser Plan legt fest, **was** zu prüfen ist; er behauptet keine bestandenen Prüfungen.

- **Synthetische Fixtures:** IFC2X3, IFC4, IFC4.3, fehlende Properties, falsche Werte, Klassifikationen, Materialien, optionale/erforderliche Anforderungen, unbekannte Facets.
- **Offizielle Schemata:** IDS-XSD, BCF-XSD, IFC-Schemata; keine selbstgebauten «ähnlichen» Formate.
- **Determinismus:** gleiche Eingabe + gleiche Engine-Version = gleicher Bericht/Hash.
- **Negativtests:** Ein nicht unterstützter IDS-Facet muss «Unsupported» ergeben, nicht «Pass».
- **Fremdprogramm:** BCF-Import in Solibri/BIMcollab/Revit nur durch Luca und nur mit freigegebenen Testdaten.
- **Datengrenze:** keine privaten Projektmodelle im Repository, keine produktiven Zugangsdaten, keine automatischen Uploads.
- **Dokumentation:** jeder Test nennt Datum, Engine-Version, Fixture, Ergebnis und nicht geprüfte Teile.

## 10. Risiken und Gegenmassnahmen

| Risiko                                               | Wirkung                              | Gegenmassnahme                                                                                                                          |
| ---------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| IDS-Checker meldet falsches «Pass»                   | Vertrauensverlust, falsche Freigaben | Fail-closed: unbekannte Facets, fehlende Properties und nicht unterstützte Versionen werden «Unsupported»/«Not Applicable», nie «Pass». |
| Property-Vererbung/Type Objects falsch interpretiert | Falsche IDS-Ergebnisse               | Gegen synthetische Vererbungs- und Typobjekt-Fälle testen; Ergebnisse pro Objekt ausweisen.                                             |
| BCF-Round-Trip verliert Daten                        | Koordination bricht                  | Alle BCF-3.0-Felder mappen, unbekannte Extensions erhalten, GUIDs stabil halten, Diff-Test.                                             |
| Offizieller Validator lädt private Modelle hoch      | Datenschutzverstoss                  | Lokaler Lauf bevorzugen; Upload nur opt-in, mit Hinweis und ohne Automatik.                                                             |
| CDE-Scope wird zu gross                              | Produkt bleibt stehen                | Metadaten und Zustandsautomat zuerst; keine vollständige Prozessberatung.                                                               |
| UK-Statuscodes werden hartcodiert                    | Falsche Schweizer Semantik           | Code-Listen pro Projekt konfigurierbar; S/A/B nur als Beispiel, nicht als ISO-Anforderung.                                              |
| IFC4.3-Alignment erzeugt falsche Geometrie           | Fachlich unbrauchbar                 | Getrennter Resolver, klare Sperren, reales Testmodell, keine stillen Näherungen.                                                        |
| Wiki driftet vom Code weg                            | Falsche Aussagen                     | `wiki/openbim/` als Quelle, Prüfdatum, Review bei jedem IFC-/BCF-/CDE-Change.                                                           |

## 11. Dokumentation und GitHub

- Die Quelle liegt unter `wiki/openbim/`.
- Die Seite [Veröffentlichung](OpenBIM-Veroeffentlichung.md) beschreibt die Pflege und die Veröffentlichung.
- Die Dokumentation wird als statische GitHub-Pages-Site aus dem öffentlichen Repository `webjungle/BauReady-OpenBIM` veröffentlicht.
- Der BauReady-Anwendungscode bleibt privat. Veröffentlicht werden nur die freigegebenen Dokumentationsseiten.
- Die veröffentlichte Fassung ist eine Kopie; die Quelle bleibt `wiki/openbim/`.

## 12. Offene Entscheidungen

1. **Zielprofil:** Wollen wir «Koordination» (IFC + BCF + IDS) oder «CDE» (ISO 19650) als Produktkern?
2. **IDS-Umfang:** Nur Prüfung externer IDS-Dateien oder auch Authoring?
3. **BCF-API:** Braucht es echte Echtzeit-Zusammenarbeit mit Fremdsystemen, oder genügt der Dateiaustausch?
4. **IFC4.3-Alignment:** Ist es für SBB/Infrastruktur ein Muss-Kriterium oder eine spätere Ausbaustufe?
5. **Schweizer Statuscodes:** Welche Status-/Suitability-Liste gilt pro Projekt? Die UK-Codes sind nicht automatisch Schweizer Standard.
6. **Standards-Owner:** Wer pflegt die Wiki und entscheidet über Konformitätsaussagen?

Ohne Entscheid zu 1–4 bleibt die Roadmap eine Optionenliste, kein verbindlicher Produktplan.
