# Kurzbeschreibung von Klappezu

## Einleitung
Wohnt man in der nähe eines Flughafens, dann können startende Flugzeuge sehr störend sein. Die Idee hinter diesem Projekt ist es mit Hilfe eines Raspberry Pi jedes mal wenn ein Flufzeug über das Haus fliegt automatisch alle Fenster zu schließen. Hierzu wird einfach der GPIO 4 geschaltet. Wie die Steuerung der Fenster zu bewerkstelligen ist, bleibt dem jeweiligen Anwender überlassen.

## Arbeitsweise 
Das Skript nutzt einen DVB-T Stick in Verbindung mit dem Pogramm dump1090 welches die Flugdaten der Flugzeuge im ADS-B Format zu empfängt. Diese Daten werden per json abgerufen und entsprechend aufbereitet.

## Konfiguration
Um das Skript an die eigenen Bedürfnisse anzupassen müssen die Folgenden Zeilen entsprechend angepasst werden:

`#Maximale Flughöhe `
`maxh=12000`

`#Richtung des Fluges in Grad von-bis`
`richtungVon=0`
`richtungBis=360`

`#Koordinaten des Planquadrats festlegen:`
`#Oben rechts:`
`latOR= 51.314961`
`lonOR= 6.721438`
`#Unten links:`
`latUL= 51.204314`
`lonUL= 6.503428 `
