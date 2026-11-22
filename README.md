# VistaEnergy – Solarstrom, Hausakku und Wallbox gemeinsam steuern

**Mehr eigenen Solarstrom nutzen und Energie dann laden, wenn es sinnvoll ist.**

VistaEnergy verbindet die Photovoltaikanlage, den Hausakku und die Wallbox in einer gemeinsamen Oberfläche. Du siehst, wohin dein Strom fließt, legst Ladezeiten fest und kannst bei einem passenden Stromtarif günstige Netzstunden nutzen.

Die Steuerung läuft auf deinem eigenen Linux-Mini-PC oder einem geeigneten Raspberry Pi. Du bedienst VistaEnergy im Browser auf dem Computer, Tablet oder Smartphone.

**[Neueste Version herunterladen](https://github.com/Masterzzz2/vista-energy-releases/releases/latest)** · [Website](https://vista-pv.com) · [Anleitung](https://vista-pv.com/anleitung) · [Häufige Fragen](https://vista-pv.com/faq) · [Hardware](https://vista-pv.com/hardware)

## Ein Blick in die Software

![VistaEnergy: Übersicht mit Live-Energiefluss, Hausakku, Wallbox und Tagesplan](docs/images/vistaenergy-dashboard.png)

*Aktuelle Oberfläche mit Beispieldaten. Die angezeigten Messwerte und Kosten stammen nicht aus einer privaten Anlage.*

---

## Was kann VistaEnergy?

| Bereich | Das kannst du damit machen |
| --- | --- |
| **Energieübersicht** | Erzeugung, Hausverbrauch, Netzbezug, Einspeisung, Hausakku und Wallbox gemeinsam verfolgen. |
| **Solarstrom fürs Auto** | Das Fahrzeug mit verfügbarem PV-Überschuss laden und den Lademodus an deinen Bedarf anpassen. |
| **Hausakku planen** | PV-Prognose, erwarteten Verbrauch und Strompreise in die Ladeplanung einbeziehen. |
| **Günstigen Netzstrom nutzen** | Bei einem geeigneten Tarif den Hausakku automatisch in günstigen Zeitfenstern laden, wenn sich das nach Verlusten und Verschleiß lohnt. |
| **Laden selbst steuern** | Den Hausakku bei Bedarf sofort aus dem Netz laden oder seine Netzladung unterbrechen. |
| **Fahrzeuge und Fahrer** | Ladepläne, Fahrerprofile und registrierte RFID-Chips für die Zuordnung der Ladevorgänge verwenden. |
| **Anschlussgrenzen beachten** | Die konfigurierte Stromgrenze je Phase und die verfügbare Leistung beim gleichzeitigen Laden berücksichtigen. |
| **Verbrauch auswerten** | Energieverläufe, Ladevorgänge und die Nutzung des eigenen Solarstroms nachvollziehen. |
| **Saisonale Verbraucher** | Die Berücksichtigung eines Pools in den Einstellungen ausschalten, beispielsweise über den Winter. |

### Hausakku: Solarstrom nutzen und günstige Stunden erkennen

Wenn wenig Sonne erwartet wird, kann Netzstrom zum richtigen Zeitpunkt günstiger sein als der spätere direkte Netzbezug. VistaEnergy vergleicht dafür die verfügbaren Preise und berücksichtigt Ladeverluste, Akkuverschleiß und den erwarteten Bedarf.

Ist die automatische Netzladung eingeschaltet und der Preisvorteil ausreichend, plant VistaEnergy passende Ladefenster. Die Ladeleistung ist auf **bis zu 5.000 W** begrenzt. Das tatsächliche Ergebnis hängt unter anderem vom Wechselrichter, Akku, Ladestand und der verfügbaren Anschlussleistung ab. Das automatische Ladeziel ist konfigurierbar; es bedeutet nicht bei jeder Installation grundsätzlich 100 %.

Ein Beispiel: Im Winter kommt kaum Solarstrom vom Dach. Dein Tarif bietet mittags günstige Stunden, während der Strom am Abend teurer wird. VistaEnergy kann den Hausakku im günstigen Zeitfenster laden und später für den Hausverbrauch nutzen. Eine feste Ersparnis lässt sich daraus nicht versprechen – entscheidend sind dein Vertrag, die Preisunterschiede und deine Anlage.

**Wichtig:** Die automatische Netzladung ist eine eigene, standardmäßig ausgeschaltete Einstellung. Bei einem Festpreis oder einem nur gemittelten Strompreis bleibt sie deaktiviert. Die Nutzung von Solarstrom und das Laden des Autos nach Bedarf funktionieren weiterhin.

### Sofort laden oder unterbrechen

Über **„Jetzt voll laden“** kannst du den Hausakku unabhängig vom aktuellen Preis mit bis zu 5.000 W aus dem Netz laden. Das Ziel ist 100 %. Die Sofortladung endet beim Erreichen des Ziels, spätestens nach vier Stunden. Ob der Akku in dieser Zeit vollständig geladen werden kann, hängt von der Anlage und dem Ausgangsladestand ab.

Mit der Kachel zum Unterbrechen kannst du die Netzladung pausieren. Ein manueller Ladeauftrag bleibt auch bei einem Festpreistarif möglich.

### Wallbox, Ladepläne und RFID

Du kannst Lademodi und Zeitpläne für deine Fahrzeuge hinterlegen. Registrierte RFID-Chips dienen zur Freigabe und Zuordnung der Ladevorgänge. Eine erforderliche Chip-Freigabe wird durch einen Ladeplan nicht ersetzt.

Die Planung berücksichtigt den gewählten Modus, verfügbare Energie und die eingestellten Anschlussgrenzen. Der Hausakku wird im normalen Automatikbetrieb davor geschützt, ungewollt das Auto zu versorgen. Bei unterstützter und eingerichteter Tesla-Anbindung stehen zusätzliche Fahrzeugdaten für die Anzeige und Planung zur Verfügung.

## Welchen Stromtarif kann ich verwenden?

Du brauchst keinen dynamischen Tarif, um VistaEnergy für Solarstrom, Eigenverbrauch und die Wallbox zu nutzen. In den Einstellungen wählst du den Tarif, den du tatsächlich abrechnest.

| Tarif / Anbieter | Einrichtung und Verhalten |
| --- | --- |
| **Festpreis / durchschnittlicher Arbeitspreis** | Deinen Bruttopreis in ct/kWh eintragen. Keine automatische Hausakku-Netzladung zur Preisoptimierung. |
| **Tag-/Nachttarif (HT/NT)** | Beide Bruttopreise und die günstigeren Zeitfenster hinterlegen. Automatisches Netzladen nur bei eingeschalteter Automatik und wirtschaftlichem Vorteil. |
| **Tibber** | Persönlichen API-Token hinterlegen. Für die Preisoptimierung ist ein tatsächlich zeitabhängig abgerechneter Vertrag erforderlich. |
| **aWATTar Deutschland / Österreich** | Land, Vertragsaufschläge und Mehrwertsteuer einstellen. |
| **Octopus Energy Deutschland** | Den dynamischen Tarif **dynamicOctopus** mit den eigenen Zugangsdaten verbinden. |
| **smartENERGY Österreich** | **smartCONTROL** auswählen und zusätzliche Vertragskosten hinterlegen. |

**Der Anbietername allein macht deinen Vertrag noch nicht dynamisch.** Wenn du beispielsweise bei Tibber einen durchschnittlichen Preis zahlst, wählst du Festpreis und trägst deinen tatsächlichen Arbeitspreis ein.

Bei aWATTar und smartENERGY müssen die zusätzlichen Preisbestandteile deines Vertrags korrekt eingetragen sein. Ein reiner Börsenpreis ist nicht automatisch dein Endkundenpreis. Bei fehlenden oder abgelaufenen Preisen startet keine automatische Hausakku-Netzladung aufgrund vermeintlich kostenloser Stromstunden.

Die Anbieteradapter sind mit simulierten API-Antworten getestet. Ein vollständiger Verbindungstest für dynamicOctopus mit einem echten Kundenvertrag steht noch aus.

## Welche Hardware wird unterstützt?

Die im laufenden Betrieb erprobte Kombination besteht aus:

- **Wechselrichter:** Fronius GEN24
- **Hausakku:** BYD Battery-Box Premium HVS
- **Wallbox:** Fronius Wattpilot über OCPP 1.6
- **Steuerrechner:** Linux-Mini-PC mit Verbindung zu den Geräten im lokalen Netzwerk

Schnittstellen für SunSpec und OCPP sind vorhanden. Daraus ergibt sich keine pauschale Zusage für jedes Gerät: Modell, Firmware und freigeschaltete Schnittstellen müssen zusammenpassen.

Für weitere Gerätekombinationen bitte vor der Installation die [Hardware-Hinweise](https://vista-pv.com/hardware) prüfen oder die Kompatibilität klären.

## Installation und erster Start

### Voraussetzungen

- Ein geeigneter Linux-Rechner, beispielsweise mit Debian, Ubuntu oder Raspberry Pi OS.
- Python **3.10 oder neuer**, systemd und Administratorrechte für die Installation.
- Netzwerkzugriff auf Wechselrichter und Wallbox sowie die benötigten aktivierten Geräteschnittstellen.
- Internetzugang für Downloads, Lizenzierung und die jeweils verwendeten Preis-, Wetter- oder Fahrzeugdienste.

### In fünf Schritten starten

1. Öffne die **[neueste Veröffentlichung](https://github.com/Masterzzz2/vista-energy-releases/releases/latest)**.
2. Lade unter **Assets** das Installationspaket `vista-energy-v…tar.gz` herunter. Die automatisch von GitHub angebotenen Archive **„Source code“** enthalten hier nur den Inhalt dieses Download-Repositories.
3. Entpacke das Installationspaket in einen eigenen Ordner und öffne dort ein Terminal. Die Datei `install.sh` liegt direkt im entpackten Ordner.
4. Starte die Installation:

   ```bash
   bash install.sh
   ```

5. Öffne anschließend im lokalen Netzwerk `http://<MINI-PC-IP>:8080/setup`. Ersetze `<MINI-PC-IP>` durch die Adresse deines Steuerrechners. Richte dort deine Anlage, deinen tatsächlichen Stromtarif und die gewünschten Funktionen ein.

Die ausführliche Einrichtung findest du in der **[Anleitung](https://vista-pv.com/anleitung)**.

## 30 Tage kostenlos testen

Du kannst VistaEnergy **30 Tage kostenlos testen**. Für die weitere Nutzung ist anschließend eine gültige, bezahlte Lizenz erforderlich.

Ohne gültige Lizenz werden nach dem Testzeitraum die Steuerung und Optimierung durch VistaEnergy pausiert. Die Freischaltung bleibt erreichbar. Die Grundfunktionen der angeschlossenen Geräte laufen nach deren eigenen Einstellungen weiter.

Aktuelle Preise und Möglichkeiten zur Freischaltung findest du auf der **[Website](https://vista-pv.com/#preise)**.

## Neue Versionen und Updates

In diesem Repository findest du die fertigen Installationspakete und die Hinweise zu den jeweiligen Änderungen:

- **[Neueste Version](https://github.com/Masterzzz2/vista-energy-releases/releases/latest)**
- **[Alle Versionen und Änderungsbeschreibungen](https://github.com/Masterzzz2/vista-energy-releases/releases)**

Zu den Paketen gehört eine Datei `SHA256SUMS`, mit der sich der Download prüfen lässt.

Das integrierte Updateverfahren prüft das Paket und sichert den bisherigen Programmstand sowie lokale Einstellungen und Daten. Bei einem fehlgeschlagenen Update ist ein Zurückrollen vorgesehen. Ältere Installationen mit abweichenden Programmverzeichnissen müssen gegebenenfalls zuerst auf das aktuelle Updateverfahren umgestellt werden. Hinweise in der jeweiligen Veröffentlichung bitte vor dem Update lesen.

## Lokaler Betrieb und Datenschutz

VistaEnergy läuft auf deinem eigenen Rechner. Einstellungen und Zugangsdaten werden auf der Installation gespeichert. Für aktivierte Dienste wie Strompreise, Wetterprognosen, Lizenzierung oder eine Tesla-Anbindung werden die jeweils benötigten externen Dienste angesprochen.

**Bitte veröffentliche keine Zugangsdaten oder privaten Anlagendaten in GitHub-Beiträgen.** Dazu gehören insbesondere API-Tokens, Passwörter, RFID-Kennungen und vollständige Konfigurationsdateien. Bei einer Supportanfrage reichen zunächst die Softwareversion, Gerätemodelle und eine Beschreibung des Problems.

## Hilfe und Kontakt

- **Website:** [vista-pv.com](https://vista-pv.com)
- **Einrichtung:** [Anleitung](https://vista-pv.com/anleitung)
- **Fragen:** [FAQ](https://vista-pv.com/faq)
- **Kompatibilität:** [Hardware](https://vista-pv.com/hardware)
- **Kontakt:** [info@vista-pv.com](mailto:info@vista-pv.com)

Dieses Repository dient der Veröffentlichung von Downloads und Versionshinweisen. VistaEnergy ist proprietäre Software; es gelten die Lizenzbedingungen des jeweiligen Installationspakets.


