# Kurzbeschreibung von Klappezu

## Einleitung
Wohnt man in der nähe eines Flughafens, dann können startende Flugzeuge sehr störend sein. Die Idee hinter diesem Projekt ist es mit Hilfe eines Raspberry Pi jedes mal wenn ein Flufzeug über das Haus fliegt automatisch alle Fenster zu schließen. Hierzu wird einfach der GPIO 4 geschaltet. Wie die Steuerung der Fenster zu bewerkstelligen ist, bleibt dem jeweiligen Anwender überlassen.

## Arbeitsweise 
Das Skript nutzt einen DVB-T Stick in Verbindung mit dem Pogramm dump1090 welches die Flugdaten der Flugzeuge im ADS-B Format zu empfängt. Diese Daten werden per json abgerufen und entsprechend aufbereitet.

## Dateien

## Konfiguration
Um das Skript an die eigenen Bedürfnisse anzupassen müssen die folgenden Zeilen in > klappezu.py entsprechend angepasst werden:

`#Maximale Flughöhe `<br>
`maxh=12000`<br>

`#Richtung des Fluges in Grad von-bis`<br>
`richtungVon=0`<br>
`richtungBis=360`<br>

`#Koordinaten des Planquadrats festlegen:`<br>
`#Oben rechts:`<br>
`latOR= 51.314961`<br>
`lonOR= 6.721438`<br>
`#Unten links:`<br>
`latUL= 51.204314`<br>
`lonUL= 6.503428 `<br>
