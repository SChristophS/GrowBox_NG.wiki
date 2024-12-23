# Hardware-Übersicht: Multifunktions-Box

Diese Dokumentation beschreibt eine universelle Box, die unterschiedliche Hardware-Komponenten vereint. Ziel ist es, 230V-Lasten zu schalten, Sensorik auszulesen und eventuelle Zusatzfunktionen (z.B. optische Anzeigen) zur Verfügung zu stellen. Die Box soll sich flexibel erweitern lassen, weshalb noch weitere Elemente geplant sind.

---

## Inhaltsverzeichnis

1. [Hauptkomponenten der Box](#1-hauptkomponenten-der-box)  
   1.1 [Gehäuse & Aufbau](#11-gehäuse--aufbau)  
   1.2 [Platine & interne Verdrahtung](#12-platine--interne-verdrahtung)  
   1.3 [RJ45-Buchsen & weitere Anschlüsse](#13-rj45-buchsen--weitere-anschlüsse)  

2. [Schaltbare Leistungselektronik](#2-schaltbare-leistungselektronik)  
   2.1 [Einbausteckdosen (230V)](#21-einbausteckdosen-230v)  
   2.2 [Relaisplatine](#22-relaisplatine)  
   2.3 [Verkabelung & Sicherheit](#23-verkabelung--sicherheit)  

3. [Sensorik](#3-sensorik)  
   3.1 [Bodenfeuchtesensor (Pino-Tech SoilWatch 10)](#31-bodenfeuchtesensor-pino-tech-soilwatch-10)  
   3.2 [Temperatur- und Luftfeuchtigkeitssensor (Asair)](#32-temperatur-und-luftfeuchtigkeitssensor-asair)  

4. [Zusätzliche Anzeigen & Erweiterungen](#4-zusätzliche-anzeigen--erweiterungen)  
   4.1 [Alive-LED oder Status-LEDs](#41-alive-led-oder-status-leds)  
   4.2 [Weitere geplante Features](#42-weitere-geplante-features)  

5. [Hinweise / Offene Punkte](#5-hinweise--offene-punkte)  
6. [Letzte Aktualisierung](#6-letzte-aktualisierung)

---

## 1. Hauptkomponenten der Box

### 1.1 Gehäuse & Aufbau
- **Gehäuse:** Staub- und spritzwassergeschütztes (möglichst IP54 oder höher) Gehäuse für den Einsatz in feuchter oder schmutziger Umgebung.  
- **Material:** Üblicherweise Kunststoff oder Metall.  
- **Öffnungen:** Für Einbausteckdosen, Kabelzuführungen, RJ45-Buchsen sowie LEDs (falls verbaut).  

*(Genauer Hersteller und Abmessungen noch festzulegen.)*

---

### 1.2 Platine & interne Verdrahtung
- **Zentrale Platine**: Beinhaltet u.a. die Relais und die Anschlüsse für Sensoren bzw. RJ45-Buchsen.  
- **Stromversorgung**: Muss ausreichend dimensioniert sein, um sowohl die Relais als auch die Sensorik und ggf. weitere Module zu versorgen.  
- **Montage**: Platine wird verschraubt oder auf Distanzbolzen fixiert, um Kurzschlüsse und Vibrationen zu vermeiden.  

---

### 1.3 RJ45-Buchsen & weitere Anschlüsse
- **RJ45-Buchsen**: Zur Verbindung externer Sensoren (z.B. Bodenfeuchte, Temperatur/Feuchte).  
  - Geplante Anzahl: Mindestens 4 Stück.  
  - **Link**: *(Hersteller/Modell noch offen, bitte ergänzen.)*  
- **Zusätzliche Anschlüsse** (optional): USB, GPIOs etc., wenn weitere Komponenten integriert werden sollen.  
- **Beschriftung**: Zum besseren Verständnis ist eine klar lesbare Beschriftung empfohlen.

---

## 2. Schaltbare Leistungselektronik

### 2.1 Einbausteckdosen (230V)
- **Modell/Hersteller**: SIROX® Schutzkontakt-Einbau-Steckdosen IP54 (blau)  
- **Anzahl**: Sechs Einbausteckdosen für den Anschluss von 230V-Verbrauchern  
- **Preis**: 5,03 € pro Stück  
- **IP-Schutzklasse**: IP54 (spritzwassergeschützt)  
- **Besonderheiten**: Rückseitige Leitungszuführung, robuste Ausführung  

*(Weitere technische Daten z.B. maximale Last, noch zu ergänzen.)*

---

### 2.2 Relaisplatine
- **Zweck**: Schaltet die 230V-Lasten für jede Einbausteckdose.  
- **Relais-Anzahl**: 6 Relais (ein Relais pro Steckdose oder Gruppe)  
- **Auslegung**: Je nach Lastanforderung (z.B. 10A, 16A?).  
- **Steuerung**: Angeschlossen an eine zentrale Steuerungseinheit (z.B. Mikrocontroller).  
- **Verdrahtung**: Muss sorgfältig isoliert und entsprechend der geltenden Sicherheitsvorschriften ausgeführt werden.

*(Hersteller/Modell der Relaisplatine kann hier vermerkt werden.)*

---

### 2.3 Verkabelung & Sicherheit
- **Kabelquerschnitte**: An die zu schaltende Stromstärke angepasst (z.B. 1,5 mm² oder 2,5 mm² für 230V-Leitungen).  
- **Isolierung**: Hochwertige Schutzmaßnahmen bei Übergängen (Kabelverschraubungen, Zugentlastung).  
- **Sicherung/Schutz**: Vor Einbau in das Gehäuse sicherstellen, dass eine passende Sicherung (z.B. Leitungsschutzschalter) vorhanden ist.  
- **Erdung**: Metallisches Gehäuse bzw. leitfähige Teile müssen korrekt geerdet sein.

---

## 3. Sensorik

### 3.1 Bodenfeuchtesensor (Pino-Tech SoilWatch 10)
- **Name**: Pino-Tech SoilWatch 10  
- **Preis**: 21,90 € (pro Sensor, 5 m Kabel)  
- **Signalart**: Analoges Ausgangssignal  
- **Versorgungsspannung**: *(hier ergänzen)*  
- **Stromaufnahme**: *(hier ergänzen)*  
- **Messbereich / Genauigkeit**: *(hier ergänzen)*  
- **Besonderheiten**: Korrosionsbeständig, für dauerhaften Erdeinsatz, mit 5 m Anschlusskabel  

*(Weitere technische Details hinzufügen, sobald bekannt.)*

---

### 3.2 Temperatur- und Luftfeuchtigkeitssensor (Asair)
- **Produktname**: Humidity and Temperature Sensor Probe (I2C) von Asair  
- **Preis**: 23,74 € (inkl. MwSt.)  
- **Link**: [Asair Sensor bei Antratek](https://www.antratek.de/humidity-and-temperature-sensor-probe)  
- **Versorgungsspannung**: *(hier ergänzen – voraussichtlich 3,3–5 V, bitte überprüfen)*  
- **Kommunikationsprotokoll**: I²C  
- **Genauigkeit (Temp/Feuchte)**: *(hier ergänzen)*  
- **Betriebstemperaturbereich**: *(hier ergänzen)*  
- **Besonderheiten**: Geschlossene Metallsonde, Feuchte- und Temperaturmessung in einem Modul  

---

## 4. Zusätzliche Anzeigen & Erweiterungen

### 4.1 Alive-LED oder Status-LEDs
- **Alive-LED**: Zeigt an, dass das System in Betrieb ist und korrekt läuft (z.B. grün blinkend).  
- **Status-LEDs pro Relais** (optional): Signalisiert, welche Steckdose gerade aktiv (eingeschaltet) ist.  
- **Wartungsanzeige** (optional): Rote LED leuchtet, wenn ein Fehlerzustand oder Wartung ansteht.  

*(Solche Anzeigen erhöhen die Bedienfreundlichkeit und helfen bei der Fehlersuche.)*

---

### 4.2 Weitere geplante Features
- **Display / Touchpanel**: Falls zukünftig eine Anzeige für Systemstatus oder Einstellungen benötigt wird.  
- **Netzwerk / WLAN-Modul**: Zur Fernsteuerung oder Datenübertragung.  
- **Erweiterte Sensorik**: Lichtstärkesensor, CO₂-Sensor etc.  

*(Im laufenden Projekt könnten noch mehr Features hinzukommen.)*

---

## 5. Hinweise / Offene Punkte
1. **Dokumentation Relais-Schaltung**: Schaltplan der Platine und Steuerung (z.B. per Mikrocontroller).  
2. **Stromversorgung**: Art der Stromquelle (z.B. Schaltnetzteil, 12V / 24V / 5V?), Kapazitäten für Relais + Sensorik.  
3. **IP-Schutz**: Bei Einsatz in feuchter Umgebung ist auf ordnungsgemäße Abdichtung der Gehäusedurchführungen zu achten.  
4. **Sicherheit**: 230V-Leitungen müssen fachgerecht installiert und abgesichert sein.  
5. **Zukünftige Upgrades**: Platz für weitere Sensoren oder Module vorsehen (RJ45-Buchsen, Steckplätze auf Platine etc.).  

---

## 6. Letzte Aktualisierung

*Bitte Datum eintragen*  
*(Diese Seite kann jederzeit erweitert und angepasst werden, wenn neue Informationen verfügbar sind.)*
