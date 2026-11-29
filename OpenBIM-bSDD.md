---
layout: default
---

<!-- openbim-source-hash: 27c91686a275a53a -->

[← Zur Übersicht](./)

# bSDD

Stand: **29.11.2026**<br>
Dienst: **buildingSMART Data Dictionary**<br>
BauReady-Status: **Offen, keine Anbindung**

## 1. Was bSDD ist

bSDD ist eine Sammlung **miteinander verknüpfter Datenwörterbücher** für die gebaute Umwelt. Der Dienst wird von buildingSMART kostenlos bereitgestellt. Die Inhalte werden von unabhängigen Organisationen veröffentlicht: internationale Klassifikationen, nationale Standards und unternehmensspezifische Vereinbarungen.

bSDD ist **kein Standard**, sondern ein **Service**. Die zugrunde liegenden Konzepte sind in folgenden ISO-Normen beschrieben:

- ISO 12006-3 (objektorientierte Informationsstruktur),
- ISO 23386 (Methodik für Eigenschaften in Datenwörterbüchern),
- ISO 23387 (Datenvorlagen für Bauobjekte).

## 2. Was bSDD enthält

- **Dictionaries:** Sammlungen von Definitionen, z. B. IFC 4.3, ETIM oder eine nationale Klassifikation.
- **Classes:** Klassen oder Objekttypen, z. B. `IfcWall` oder eine fachliche Wandklasse.
- **Properties:** Eigenschaften mit Definition, Datentyp, Einheit und erlaubten Werten.
- **Materials:** Materialdefinitionen.
- **URIs:** Eindeutige Bezeichner, die in IFC und IDS referenziert werden können.

bSDD enthält **keine projekt- oder produktspezifischen Daten**. Es ist keine Projektbibliothek, kein Produktkatalog und kein Ersatz für eine Klassifikation.

## 3. Referenzierung in IFC und IDS

bSDD wird nicht als Kopie in das Modell geschrieben, sondern über **URIs referenziert**. Die wichtigsten Mapping-Punkte:

| bSDD-Inhalt        | IFC (IFC4/IFC4.3)                                         | IDS 1.0                     |
| ------------------ | --------------------------------------------------------- | --------------------------- |
| Dictionary-Name    | `IfcClassification.Name`                                  | `ids:classification.system` |
| Dictionary-URI     | `IfcClassification.Specification` bzw. `Location`         | `ids:classification.uri`    |
| Dictionary-Version | `IfcClassification.Edition`                               | über URI                    |
| Class-Code         | `IfcClassificationReference.Identification`               | `ids:classification.value`  |
| Class-URI          | `IfcClassificationReference.Location`                     | `ids:classification.uri`    |
| Property-Name      | `IfcPropertySingleValue.Name`                             | `ids:property.baseName`     |
| Property-URI       | `IfcPropertySingleValue.Specification` bzw. `Description` | `ids:property.uri`          |
| Material-Name      | `IfcMaterial.Name`                                        | `ids:material.value`        |
| Material-URI       | Klassifikationsreferenz                                   | `ids:material.uri`          |

Die genaue Abbildung unterscheidet sich zwischen IFC2X3, IFC4 und IFC4.3. In IFC2X3 gibt es beispielsweise kein `IfcClassification.Specification`; dort wird teilweise mit `Source` gearbeitet. Ein Werkzeug muss diese Unterschiede kennen, sonst gehen URIs beim Import/Export verloren.

## 4. bSDD, IDS und Klassifikation

### bSDD ist nicht IDS

- **bSDD** definiert, was ein Begriff bedeutet: «Was ist eine Wand?», «Welche Eigenschaft heisst FireRating?».
- **IDS** fordert, welche Informationen für ein Projekt geliefert werden müssen: «Jede Wand braucht FireRating.»

IDS kann bSDD-URIs referenzieren, um Missverständnisse zu vermeiden. bSDD allein prüft kein Modell.

### bSDD ist nicht Klassifikation

bSDD kann Klassifikationen enthalten und referenzieren, ersetzt aber keine Projektklassifikation wie eBKP-H, AKS, Uniclass oder OmniClass. Diese bleiben projekt- und marktspezifisch.

### bSDD ist kein Produktkatalog

bSDD enthält allgemeine Definitionen, keine konkreten Produkte, Preise, Lieferanten oder projektbezogenen Eigenschaften.

## 5. BauReady-Stand

Im Arbeitsbaum vom 29.11.2026 gibt es:

- keine bSDD-Anbindung,
- keine URI-Auflösung,
- keine Erhaltung von `IfcClassification`-/`IfcClassificationReference`-Daten beim Import/Export,
- keine IDS-`uri`-Unterstützung.

Der geplante **FDK-Katalog** ist ein interner Produkt-/Objektkatalog mit IFC-, AKS- und eBKP-Mapping. Er ist **kein bSDD** und darf nicht als bSDD-konform bezeichnet werden. Ein interner Katalog kann bSDD-URIs referenzieren, wenn er sie speichert und ausgibt; das ist aber noch nicht implementiert.

## 6. Minimal sinnvolle bSDD-Anbindung

Eine erste, read-only Integration wäre:

1. **URI auflösen:** bSDD-URI in Dictionary, Class oder Property auflösen.
2. **Cache:** Definitionen lokal zwischenspeichern, inklusive Version und Ablaufdatum.
3. **Anzeige:** Name, Code, Definition, Datentyp, Einheit und erlaubte Werte anzeigen.
4. **Erhaltung:** Beim IFC-Import/Export `IfcClassification` und `IfcClassificationReference` nicht verlieren.
5. **IDS:** `ids:classification.uri`, `ids:property.uri` und `ids:material.uri` beim IDS-Check berücksichtigen.
6. **Offline:** Ohne Netzwerk den letzten Cache verwenden und den Stand sichtbar machen.
7. **Unbekannte URI:** Als Warnung ausweisen, nicht als Fehler und nicht als «bestanden».

## 7. Was BauReady nicht bauen sollte

- **Kein bSDD-Authoring.** Inhalte werden von unabhängigen Organisationen gepflegt.
- **Kein bSDD-Hosting.** Das ist ein eigener Dienst, keine BauReady-Funktion.
- **Keine «bSDD-Zertifizierung».** Es gibt keine solche Konformitätsaussage.
- **Keine automatische Übernahme unbekannter Definitionen.** Erst auflösen, dann anzeigen, dann bewusst verwenden.

## 8. Abnahmekriterien

- Bekannte bSDD-URIs werden korrekt aufgelöst und angezeigt.
- Unbekannte oder nicht erreichbare URIs führen zu einer sichtbaren Warnung.
- IFC-Import/Export erhält Klassifikations-URIs und -Codes.
- IDS-Checks mit `uri` verwenden die Referenz, nicht nur den Anzeigenamen.
- Offline-Cache ist versioniert und zeigt sein Alter.
- Keine privaten oder projektbezogenen Daten werden an bSDD gesendet.

## 9. Zulässige und unzulässige Aussagen

**Zulässig:**

- «BauReady kann bSDD-URIs anzeigen und beim IFC-Austausch erhalten» — **erst nach Implementierung und Abnahme**.
- «Der FDK-Katalog ist ein interner Katalog, kein bSDD.»

**Unzulässig heute:**

- «BauReady ist bSDD-konform.»
- «BauReady nutzt bSDD.»
- «bSDD ersetzt IDS.»
- «bSDD ist ein Standard.»

## 10. Quellen

- buildingSMART bSDD: <https://www.buildingsmart.org/users/services/buildingsmart-data-dictionary/>
- bSDD-Referenzierung in IFC/IDS: <https://technical.buildingsmart.org/services/bsdd/referencing-bsdd-in-ids-and-ifc/>
- bSDD-Datenstruktur: <https://technical.buildingsmart.org/services/bsdd/data-structure>
- BauReady-Code: keine bSDD-Implementierung im Arbeitsbaum
