**Automation täglicher Export des Stromverbrauches via Octopus API**

Ich habe mir in Home Assistant eine Automation geschrieben, welche automatisch ein Google Sheet befüllt, um die Abrechnung von Octopus mit den unterschiedlichen Arbeitspreisen zu unterschiedlichen Uhrzeiten etwas besser überprüfen zu können.  

Dort landen die folgenden Daten drin:  
![alt text](https://github.com/TRON4R/Octopus-Energy-Exporte-via-Home-Assistant/blob/main/files/grafik_vorschau_google_sheet.png)  

Diese Daten kann man sich einfach aus den Attributen der Entität  
`sensor.previous_accumulative_consumption_electricity_<zähler-id>_a_<kundennummer>`  
für den Vortag ziehen. D.h. sobald diese Entität einen neuen Wert hat (meistens so gegen 10:55 bis 11:00 Uhr am Folgetag) geht mein Script hin und schreibt diese Werte (bis zur mit "D" bezeichneten Spalte - das "D" steht da auch nur drin, weil die Google Sheet-Integration nicht mit leeren Spaltennamen umgehen kann) dann automatisch in die nächste freie Zeile. (Alles nach Spalte "K" sind nur weitere interne Kontrollsummen).
  
Die Summen passen auch zu den im Webportal angezeigten Werten.  

![alt text](https://github.com/TRON4R/Octopus-Energy-Exporte-via-Home-Assistant/blob/main/files/grafik_octopus_werte_webportal.png)  

Ein weiterer Grund, warum ich das eingerichtet habe:
Da ich ja leider von Octopus seit der Aktivierung des Smartmeters am 16.10. nicht mehr monatlich abgerechnet werde, sondern immer vom 16. bis zum 15. des Folgemonats, kann ich auf diese Weise die Abrechnung jetzt auch für diese Segmentierung, welche nicht mehr von Monatsanfang bis Monatsende reicht, besser kontrollieren. Denn das Portal von Octopus Energy und auch mein Fusion Solar Portal von Huawei aggregieren die Daten natürlich immer nur für einen glatten Monat. 

D.h. mit dieser Tabelle merkt man zum einen, falls Octopus mal wieder lustig Daten nachträglich interpolieren sollte (dann wird die Abweichung zu den Wechselrichter-Zahlen [in meinem Fall Huawei] zu groß) und man würde es auch merken, wenn Octopus in der Abrechnung ein paar kWh an einem Tag vom günstigen Go-Tarif in den teureren Standard-Tarif verschieben sollte.

Ohne diese Tagessummen hat man sonst leider keine Chance, die Octopus-Abrechnung auch nur ansatzweise überprüfen zu können.
Es ist schon seltsam, dass im Bereich Strom alles bis zu Tode geregelt und normiert ist (Stichwort "Eichrecht", welches nur in Deutschland so existiert. Selbst die holländischen Alfen-Wallboxen verwenden das deutsche Wort im Interface!), aber bei der Abrechnung an den Endkunden kann dann brutto und netto lustig gemischt werden und es scheint auch OK zu sein, die Werte für Go vs. Std. nur als eine Monatssumme abzuliefern und eine lustige Grafik dazu in die Rechnung zu drucken, wo man anhand von blauen und roten Balken die jeweiligen Einzelwerte überhaupt nur mit Zuhilfenahme eines Lineals dann grob erraten darf:

![alt text](https://github.com/TRON4R/Octopus-Energy-Exporte-via-Home-Assistant/blob/main/files/grafik_verbrauch_pro_tag_bar_chart.png)  

Die HA-Automation besteht im Wesentlichen aus zwei Komponenten:

**I. Zum einen aus drei Helfern zur Erfassung des Stromverbrauchs zu bestimmten Zeiten:**
Die braucht man, um erst einmal den 24h durchgehend zählenden Huawei-Zähler in zwei separate Zähler für die Go-Zeit und die Standard-Zeit zu zerteilen.

Das sind simple Utility-Meter, die auf der Verbrauchsentität von dem Wechselrichter basieren:

![alt text](https://github.com/TRON4R/Octopus-Energy-Exporte-via-Home-Assistant/blob/main/files/octopus_verbrauch_helfer_standard.png)  

Das müsstest Du bei Deiner PV-Anlage dann analog auf der entsprechenden Netzverbrauchszähler-Entität Deines Wechselrichters oder Smartmeters basieren lassen.

Die Einstellung _"regelmäßige Rückstellung"_ ist aktiv, damit im Falle eines Zählerresets seitens des Wechselrichters (z.B. bei einem Tausch desselben wegen Defekt) Home Assistent damit klar kommt, wenn der Zählerwert sinkt.

Die anderen Parameter kannst Du dem grauen Bereich im Hintergrund entnehmen.

Zum Anlegen also einfach auf Helfer → Verbrauchszähler klicken und dann entsprechend alles ausfüllen (das sieht beim ersten Anlegen etwas anders aus als der Screenshot oben, da ist HA leider nicht so ganz konsistent). Nettoverbrauch und Differenzwerte müssen auf AUS bleiben.

Wichtig: Du musst zweimal auf "unterstützte Tarife" klicken und dann einmal "Standard" und einmal "Go" eingeben.

Home Assistant legt dann automatisch die folgenden drei Helfer an (die gehören auch dauerhaft zusammen. Löscht Du einen davon, verschwinden die anderen beiden automatisch mit):

Octopus Verbrauch Helfer (Entitäts-ID: select.octopus_verbrauch_helfer)
Octopus Verbrauch Helfer Standard (Entitäts-ID: sensor.octopus_verbrauch_helfer_standard)
Octopus Verbrauch Helfer Go (Entitäts-ID: sensor.octopus_verbrauch_helfer_go)

**II. Zum anderen die Automation, die entsprechend zu den beiden Uhrzeit (0:00 und 5:00) den ersten Helfer zwischen Standard und Go umschaltet.**

[Automationen/Octopus Verbrauchszähler umschalten](https://github.com/TRON4R/Octopus-Energy-Exporte-via-Home-Assistant/blob/main/Automationen/Octopus%20Verbrauchsz%C3%A4hler%20umschalten)  

Wie man in der YAML sieht, sind das bei mir noch zwei Verbrauchszähler-Helfer mehr, weil ich als vorsichtiger Mensch gleich noch neben dem dauerhaft kumulierenden Zähler einen Tageszähler und einen Monatszähler haben wollte, die sich dann automatisch am Tagesende und Monatsende resetten.

Die legst Du im Prinzip genauso an, wie oben den ersten Helfer, aber stellst dann noch im Feld "_Zyklus der Zählerrückstellung_" anstelle von "_Kein Zyklus"_ entsprechend beim Tageszähler _"Täglich"_ und beim Monatszähler _"Monatlich"_ ein. Dann springen die jeweils um Mitternacht am Tagesende bzw. Monatsende immer automatisch auf 0 zurück und Du hast eine schöne Reihe an Tageswerten und Monatswerten ohne nochmal irgendwie den kumulierenden Zähler mit zwei Abfragen und Subtraktion von Anfangswert vom Endwert bemühen zu müssen. Als Namen entsprechend _"Oktopus Verbrauch Helfer Tageswerte"_ und _"Oktopus Verbrauch Helfer Monatswerte_" verwenden oder den Entitäts-Namen im YAML-Code anpassen.

Damit hast Du im Prinzip auch alles, was neben der [[Octopus Germany Integration](url)](https://github.com/thecem/octopus_germany) von [thecem](https://github.com/thecem) zur Datenerfassung notwendig ist. Der Rest ist dann ein täglicher Export der gesammelten Daten in eine CSV, ein Google Sheet oder eine sonstige Tabelle Deiner Wahl.

Ich persönlich mag Google Sheets, weil die überall verfügbar sind und man kein Excel installiert haben muss und >90% der Aufgaben darin genauso gut erledigt werden können.

Und in HA gibt es auch eine schöne Integration, die beim ersten Mal zwar etwas fummelig einzurichten ist, aber dann HA die Möglichkeit gibt, Dokumente für einen zu erstellen und zu füllen. Ich habe dafür natürlich nicht meinen Haupt-Google-Account genommen, sondern den Google-Account, den wir für einen unwichtigen Android-Fernseher anlegen mussten (und dann meinem Hauptuser wiederum Zugriffsrechte auf diese Dokumente gegeben).
Aber das kann natürlich jeder handhaben, wie er oder sie möchte und des dem persönlichen Risikogeschmack und -bewusstsein entspricht.

Den nachfolgenden Code dann einfach wieder als YAML-Code in eine neue Automation einbauen. Der erledigt dann den täglichen Export der Daten in ein per Token hinter `config_entry:` verknüpftes Google Sheet.

Wie man die Google Sheet Integration ans Laufen bekommt, ist wie gesagt beim ersten Mal etwas Gefummel mit API-Freischaltungen und Tokens hin- und herkopieren. Das erklärt einem aber eine KI wie Gemini ziemlich gut (ist ja schließlich auch von Google 😄) und hilft einem auch dabei, wenn es bei irgendeinem der notwendigen Schritte mal haken sollte.

Man sollte nur nicht auf die KI reinfallen und das "Projekt" (ein solches muss man für eine Google API-Freigabe anlegen) nicht aus dem Testmodus herausnehmen, denn dann läuft der gerade eingerichtete Token nach nur einer Woche ab. Ich hatte Gemini 3 Pro explizit danach befragt und das halluzinierte dann was von angeblich erforderlichen Testfreigaben des Projektes durch Google und deswegen wäre der Testmodus völlig ausreichend. Das war beides Käse, wie ich nach 7 Tagen festgestellt habe, als der Export plötzlich stoppte. Und es hat auch nicht die ganze Welt Zugriff auf Dein Projekt, wie die Warnungen von Google suggerieren, sondern nur Leute, die den API-Integrationsprozess durchlaufen und die Tokens bekommen haben (dazu braucht man dann aber wiederum Deine Zugangsdaten, d.h. Du behältst die volle Kontrolle darüber, wer Dein Google Sheet beschreiben darf und wer nicht).

[Automationen/Export: Täglicher Stromvergleich zu Google Sheets](https://github.com/TRON4R/Octopus-Energy-Exporte-via-Home-Assistant/blob/main/Automationen/Export%3A%20T%C3%A4glicher%20Stromvergleich%20zu%20Google%20Sheets)  

Achtung:
Unbedingt checken, dass die Entitäts-Namen in diesem Script auch identisch zu Deinen Entitäts-Namen sind. Also Deine Tageswert-Entität auch `sensor.octopus_verbrauch_helfer_tageswerte_go` heißt. Oder halt hier im Skript dann die Entitäts-Namen anpassen.
Und natürlich auch den Entitäts-Namen `sensor.previous_accumulative_consumption_electricity_1-zähler-id_a_octo-kundenummer` durch den Namen Deiner entsprechenden Entität ersetzen. Sprich Deine Zählernummer und Kundennummer von OE dort eintragen.

Das Skript legt dann beim ersten Mal in dem Google Sheet automatisch die Überschriften für die Spalten an. Die zusätzliche Spalten im Screenshot von mir habe ich händisch ins Google Sheet eingefügt. Simple Differenzen oder die Anzeige von Prozentwerten sollte ja jeder selbst hinbekommen.
Die erste von der Integration ebenfalls automatisch angelegte Spalte auf keinen Fall löschen (auch wenn sie doof aussieht). Aber dann hört die Integration auf zu funktionieren.

Man kann das Meiste in dem Google Sheet übrigens auch beliebig formatieren (z.B. fettgedruckt oder in anderen Farben, mit % als Einheit oder selbstgebauten Zellformatierungen für Einheiten wie kWh). Nur leere unbenannte Spalten mag die Integration nicht. Sobald man eine leere Zwischenspalte zwischen zwei beschriftete Spalten einfügt, schreibt der nächste Export die Daten in total falsche Spalten. Daher immer eine Überschrift einbauen bis zur letzten benutzten Spalte. Rechts davon kann natürlich alles leer bleiben.

Aber man kann das alles auch gut testen, bevor man es dann in die Produktion entlässt und muss nicht bis zum nächsten Tag warten.
Einfach zu einem beliebigen Zeitpunkt die Automation manuell in HA starten und dann schreibt sie die aktuellen Werte in die nächste freie Zeile im Sheet. Das kann man hinterher wieder löschen, da die Werte vor 11 Uhr am Morgen keinen Sinn machen, weil Octopus da die Vortagesstromverbrauchswerte noch nicht in der API aktualisiert hat.


Entitäten:
- Octopus Verbrauch des Vortages: `sensor.previous_accumulative_consumption_electricity_<zähler-id>_a_<kundennummer>`
 (wird erstellt durch die Installation der Octopus Germany Integration)
- Verbrauchs-Entität bei Huawei-Wechselrichtern: sensor.huawei_smartmeter_verbrauch 
 (die heißt bei anderen Herstellern natürlich anders)

Die folgenden drei Entitäten werden alle automatisch durch das Anlegen des _Verbrauchszählers_ erstellt:
- Octopus Verbrauch Helfer (Entitäts-ID: select.octopus_verbrauch_helfer)
- Octopus Verbrauch Helfer Standard (Entitäts-ID: sensor.octopus_verbrauch_helfer_standard)
- Octopus Verbrauch Helfer Go (Entitäts-ID: sensor.octopus_verbrauch_helfer_go)


---

`<zähler-id>` = Zählernummer | Beispiel: 1LGZ0012345678  
`<kundennummer>` = Octopus Kundennummer | Beispiel: E2CA1234

[Google Sheets Beispiel Template](https://docs.google.com/spreadsheets/d/1x4wQZoPW6zFzVKjM5QcbW7V8iw4dz5Z-hDhKgYi0gLY/edit?gid=377757050#gid=377757050)  