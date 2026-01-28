Wer das Modul 3 nach § 14a EnWG aktiviert hat, der profitiert von variablen Netztentgelten. Diese verrechnet der Netzbetreiber (VNB) über den Stromanbieter (Lieferanten) mit dem Endkunden. Diese Netzentgelte sind in drei verschiedene Tarifstufen unterteilt. Zu vom VNB festgelegten Zeiten sind diese je nach Uhrzeit höher (HT = Hochlasttarifstufe) niedriger (NT = Niedriglasttarifstufe) oder wie zum bisherigen Standard (ST = Standardtarifstufe). Die Standardtarifstufe ist der Preis, den man bisher ohne Modul 3 als Netzentgelt entrichtet hat.

Durch diese Unterteilung ergeben sich nun drei verschiedene Netzentgelte, welche sich auf mehrere Zeitslots am Tag verteilen. Jeder Netzbetreiber kann diese Zeitfenster selbst festlegen. In der Regel werden die variablen Netzentgelte nicht in allen Monaten gewährt sondern nur in bestimmten Quartalen.

Nimmt man nun folgende fiktive Netzentgelte und Zeiträume an, erhält man die folgende Tabelle.

| Tarifstufe   | Zeitraum           | Netzentgelt (ct/kWh)  |
| ------------- |-------------|:-------------:|
| Niedriglasttarifstufe (NT) | 00:00 - 06:00      |    2,69 |
| | 22:00 - 00:00 |
| Standardtarifstufe (ST)      | 06:00 - 07:45| 6,72 |
| | 12:15 - 16:15 |
| | 18:45 - 22:00 |
| Hochlasttarifstufe (HT)      | 07:45 - 12:15      |   9,97 |
| | 16:15 - 18:45 |

Aus dieser Tabelle ergeben sich drei unterschiedliche Strompreise am Tag. Dadurch ergeben sich Preise ober- und unterhalb des eigentlich abgeschlossenen Strompreises.

Hat man nun zusätzlich z.B. den intelligent Go Tarif bei Octopus abgeschlossen, hatte man ja bereits vor der Aktivierung des Modul 3 zwei Strompreise am Tag.  

Hier mal ein Beispiel: 
| Zeitraum | Arbeitspreis (ct/kWh) | Octopus Tarifoption
| ------------- |:-------------:|-------------|
| 00:00-05:00 | 16,33 | iGo
| 05:00-00:00 | 29,36 | Standard

Soll nun der Arbeitspreis für die Zeit im iGo Fenster berechnet werden, muss die Differenz der Standardtarifstufe (ST) und der Niedriglasttarifstufe (NT) vom iGo Arbeitspreis abgezogen werden.

iGO - (ST - NT) = NT + iGO  
16,33 ct/kWh - (9,97 ct/kWh - 2,69 ct/kWh) = 12,30 ct/kWh

Diese Rechnung muss für alle NT und HT Zeiträume durchgeführt werden und führt dann zu folgendem Ergebnis:

Q1 & Q4: Anwendung Modul 3

| Zeitslot | Arbeitspreis (ct/kWh) | Tarifstufe + Octopus Tarifoption
| ------------- |:-------------:|-------------|
| 00:00-05:00 | 12,30 | NT + iGo
| 05:00-06:00 | 25,33 | NT + Standard
| 06:00-07:45 | 29,36 | ST + Standard
| 07:45-12:15 | 32,61 | HT + Standard
| 12:15-16:15 | 29,36 | ST + Standard
| 16:15-18:45 | 32,61 | HT + Standard
| 18:45-22:00 | 29,36 | ST + Standard
| 22:00-00:00 | 25,33 | NT + Standard

Q2 & Q3: keine Anwendung Modul 3
| Zeitraum | Arbeitspreis (ct/kWh) | Octopus Tarifoption
| ------------- |:-------------:|-------------|
| 00:00-05:00 | 16,33 | iGo
| 05:00-00:00 | 29,36 | Standard

Somit ergeben sich sieben Zeiten mit vier unterschiedlichen Arbeitspreisen in den Quartalen 1 und 4. Wer hier seine Monatsrechnung nachvollziehen will, steht also vor einer großen Aufgabe.

Mittels Home Assistant können nun wie bereits im ersten Teil Helfer erstellt werden, die den Tag in die einzelnen Zeitslots unterteilen. Diese Helfer erfassen den Verbrauch eines beliebigen vorhandenen Energiemessgerätes, wie z.B. einem Shelly Pro 3EM oder eineS Tibber Pulse.

[Automationen/Octopus Verbrauchszähler umschalten (Modul 3)](https://github.com/TRON4R/Octopus-Energy-Exporte-via-Home-Assistant/blob/main/Automationen/Octopus%20Verbrauchsz%C3%A4hler%20umschalten)  

[Automationen/Export: Täglicher Stromvergleich zu Google Sheets (Modul 3)](https://github.com/TRON4R/Octopus-Energy-Exporte-via-Home-Assistant/blob/main/Automationen/Octopus%20Verbrauchsz%C3%A4hler%20umschalten%20(Modul%203))

| Entitäten | Bezeichnung
| ------------- |-------------|
| `select.octopus_verbrauch_helfer` | aktuelle Octopus Tarifoption  
| `select.octopus_verbrauch_helfer_modul_3` | § 14a Modul 3 Tarifstufe  
| `sensor.octopus_verbrauch_helfer_modul_3_tageswerte_nt_go` | Verbrauch Modul 3 NT_GO  
| `sensor.octopus_verbrauch_helfer_modul_3_tageswerte_nt` | Verbrauch Modul 3 NT  
| `sensor.octopus_verbrauch_helfer_modul_3_tageswerte_st` | Verbrauch Modul 3 ST  
| `sensor.octopus_verbrauch_helfer_modul_3_tageswerte_ht` | Verbrauch Modul 3 HT  
| `sensor.octopus_verbrauch_helfer_monatswerte_standard` | Octopus Verbrauch Monat Standard
| `sensor.octopus_verbrauch_helfer_tageswerte_go` | Octopus Verbrauch Tag Go  
| `sensor.octopus_verbrauch_helfer_tageswerte_standard` | Octopus Verbrauch Tag Standard  
| `sensor.previous_accumulative_consumption_electricity_<zähler-id>_a_<kundennummer>` | Octopus Verbrauch Vortag Go + Standard 

Zusätzlich kann man eine Übersichtsseite in Home Assistant erstellen um sich einen schnellen Überblick über die Werte zu verschaffen:  
![alt text](https://github.com/TRON4R/Octopus-Energy-Exporte-via-Home-Assistant/blob/main/files/pic_HA_card.png)  
Der [YAML Code](https://github.com/TRON4R/Octopus-Energy-Exporte-via-Home-Assistant/blob/main/HA%20cards/%C3%9Cbersicht%20Tarifstufen) kann in ein Dashboard eingefügt werden.  

**An dieser Stelle herzlichen Dank an [Sebastian-ninety](https://github.com/Sebastian-ninety), ohne den dieses Repository vermutlich nicht gestartet wäre und der den Code und den Text für diese Automation geschrieben hat.**