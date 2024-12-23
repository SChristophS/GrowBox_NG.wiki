# Übersicht – Bewässerungs- und Schaltbox mit 6 Relais

In diesem Projekt wird eine Box gebaut, die sechs Relais zur Schaltung von 230V-Verbrauchern bereitstellt. Zusätzlich werden vier RJ45-Buchsen eingebaut, über die verschiedene Sensoren angeschlossen werden können: drei Bodenfeuchtesensoren und ein Temperatur-/Luftfeuchtigkeitssensor. Auf dieser Seite werden die verwendeten Hardwarekomponenten kurz beschrieben und deren Eckdaten (sofern bekannt) aufgelistet.

---

## Inhaltsverzeichnis

1. [230V-Einbausteckdosen (IP54)](#1-230v-einbausteckdosen-ip54)  
2. [Relais & Box-Gehäuse](#2-relais--box-gehäuse)  
3. [Bodenfeuchtigkeitssensoren (Pino-Tech SoilWatch 10)](#3-bodenfeuchtigkeitssensoren-pino-tech-soilwatch-10)  
4. [Temperatur- und Luftfeuchtigkeitssensor (Asair)](#4-temperatur--und-luftfeuchtigkeitssensor-asair)  
5. [Kostenübersicht](#5-kostenübersicht)  
6. [Weitere technische Daten](#6-weitere-technische-daten)  
7. [Hinweise / Offene Punkte](#hinweise--offene-punkte)  
8. [Letzte Aktualisierung](#letzte-aktualisierung)

---

## 1. 230V-Einbausteckdosen (IP54)

**Hersteller/Produkt**: SIROX® Schutzkontakt-Einbau-Steckdosen IP54 (blau)  
**Bestellmöglichkeit**: Amazon (oder andere Online-Shops)  
**Farbe**: Blau  
**IP-Schutzklasse**: IP54 (spritzwassergeschützt)  
**Preis**: 5,03 € pro Stück  
**Versorgungsspannung**: 230V AC  
**Leistungsdaten**: *(noch zu ergänzen)*  

**Besonderheiten**:

- Rückseitige Leitungszuführung  
- Für robusten Außeneinsatz geeignet  

*(Weitere technische Daten zur Steckdose ggf. hier ergänzen.)*

---

## 2. Relais & Box-Gehäuse

- **Relais-Anzahl**: 6 Relais  
- **Auslegung**: Schalten von 230V-Lasten  
- **Gehäuse**: *(noch nicht spezifiziert / Hersteller unbekannt)*  
- **Sonstiges**:  
  - Geplante Montage der Relais-Platine und der Einbausteckdosen in einem gemeinsamen Gehäuse  
  - RJ45-Buchsen zur Anbindung der Sensoren  

*(Falls du ein konkretes Relais-Modul oder Gehäuse verwendest, die Daten hier ergänzen.)*

---

## 3. Bodenfeuchtigkeitssensoren (Pino-Tech SoilWatch 10)

**Name**: Pino-Tech SoilWatch 10  
**Version**: *(falls bekannt)*  
**Preis**: 21,90 € (pro Sensor, 5 m Kabel)  
**Versorgungsspannung**: *(hier ergänzen)*  
**Stromaufnahme**: *(hier ergänzen)*  
**Signalart**: Analoges Ausgangssignal  
**Messbereich**: *(hier ergänzen)*  
**Genauigkeit**: *(hier ergänzen)*  
**Korrosionsbeständigkeit**: Ja (speziell beschichtet)  

**Besonderheiten**:

- 5 m Anschlusskabel  
- Für dauerhaften Erdeinsatz konzipiert  

*(Weitere technische Details hinzufügen, sobald bekannt.)*

---

## 4. Temperatur- und Luftfeuchtigkeitssensor (Asair)

**Produktname**: Humidity and Temperature Sensor Probe (I2C) von Asair  
**Preis**: 23,74 € (inkl. MwSt.)  
**Link**: [Asair Sensor bei Antratek](https://www.antratek.de/humidity-and-temperature-sensor-probe)  
**Versorgungsspannung**: *(hier ergänzen – voraussichtlich 3,3–5 V, bitte überprüfen)*  
**Kommunikationsprotokoll**: I²C  
**Genauigkeit Temperatur**: *(hier ergänzen)*  
**Genauigkeit Feuchte**: *(hier ergänzen)*  
**Betriebstemperaturbereich**: *(hier ergänzen)*  

**Besonderheiten**:

- Geschlossener Sensor in einer Metallsonde (vermutlich)  
- Feuchte- und Temperaturmessung in einem Modul  

*(Weitere Informationen über Genauigkeit, Einsatztemperatur etc. hier ergänzen.)*

---

## 5. Kostenübersicht

| Komponente                      | Preis pro Stück | Menge | Gesamtpreis   |
|--------------------------------|-----------------|-------|---------------|
| SIROX Einbausteckdose IP54     | 5,03 €          | 6     | (berechnen)   |
| Pino-Tech SoilWatch 10         | 21,90 €         | 3     | (berechnen)   |
| Asair T/H-Sensor               | 23,74 €         | 1     | (berechnen)   |
| Relaismodul                    | (unbekannt)     | 6     | (berechnen)   |
| Box-Gehäuse                    | (unbekannt)     | 1     | (berechnen)   |
| Sonstiges                      | (unbekannt)     | -     | (berechnen)   |

*(Bitte die fehlenden Daten entsprechend ausrechnen und ergänzen.)*

---

## 6. Weitere technische Daten

Nachfolgend noch einige Felder für wichtige technische Daten, die du ggf. nachträglich aus dem Internet oder Datenblättern ergänzen kannst:

| Parameter                                     | Wert / Bereich | Quelle / Datenblatt |
|-----------------------------------------------|----------------|----------------------|
| Max. Schaltleistung Relais                    |                |                      |
| Versorgungsspannung Relais                    |                |                      |
| Max. Umgebungstemperatur (Gehäuse)            |                |                      |
| Genauigkeit SoilWatch 10                      |                |                      |
| Ausgangssignalbereich SoilWatch 10            |                |                      |
| Asair Sensor Temperaturbereich                |                |                      |
| Asair Sensor Feuchtebereich                   |                |                      |
| Montageart Gehäuse                            |                |                      |
| IP-Schutzklasse Gehäuse                       |                |                      |

*(Ergänze diese Tabelle nach Bedarf.)*

---

## Hinweise / Offene Punkte

1. **Dokumentation Relais-Schaltung**: Schaltplan und Steuerung noch offen.  
2. **Stromversorgung**: Wie wird der gesamte Aufbau (Relais, Sensoren, Controller) mit Spannung versorgt?  
3. **Kabeldurchführungen**: IP54 bleibt nur erhalten, wenn sauber abgedichtet wird.  
4. **Sicherheitsaspekte**: 230V-Bereich fachgerecht absichern und trennen.

---

## Letzte Aktualisierung

*Bitte Datum eintragen*  

*(Diese Seite kann jederzeit erweitert und angepasst werden, wenn neue Informationen verfügbar sind.)*
