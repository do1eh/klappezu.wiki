#Installation auf Raspberry Pi#

##Installation nötiger Software
1. dump9012 installieren (siehe http://www.satsignal.eu/raspberry-pi/dump1090.html)<br>
2. requests installieren: `sudo apt-get install python-requests`<br>
3. screen installieren: `sudo apt-get install screen`<br>
4. Testen:<br>
   Starten des Servers: `dump1090 --interactive --net --aggressive --enable-agc`<br>
   Browser öffnen: `http://ip_des-pi:8080`<br>
   Jetzt sollte eine Googlekarte mit den Flugzeugen die empfangen werden erscheinen.<br>

## Installation Skript
1. Ins Homeverzeichnis wechseln: `cd ~` 
5. Wenn alles geklappt hat: Skript von DO1EH auf pi kopieren:<br>
   `git clone git://github.com/do1eh/klappezu.git`
6. Parameter im Skript einstellen wann die Fenster geschlossen weden sollen:<br>
   `sudo nano klappezu.py`<br>
   Relativ weit oben kann man folgendes anpassen:<br>
   Maximale Höhe die ein Flugzeug fliegen darf<br>
   Richtung in die die Flieger fliegen dürfen<br>
   Koordinatenquadrat (oben rechts, unten links).<br>
   Einfach in googlemaps irgendwohin klicken und die<br>
   Koordianten copy und pasten.<br>

###Autostart

Um nicht bei jedem Neustart des Raspberry Pi den Server und das Skript neu starten zu müssen wird nun der Server und das Skript als initD Skript eingerichtet, so dass beides beim Start des Pi automatisch startet.

Um die Ausgaben beiden Anwendungen in einer ssh Sitzung kontrollieren zu können werden beide jeweils in einer Screen instanz gestartet.

1. Kopieren der beiden Startskripte nach init.d<br><br>
   `sudo mv klappezu.sh/etc/init.d/`<br>
   `sudo mv dump1090.sh/etc/init.d/`<br>

2. Ausführbar machen der Skripte<br>
   `sudo chmod +x /etc/init.d/klappezu.sh`<br>
   `sudo chmod +x /etc/init.d/dump1090.sh`<br>

3. Automatisches Starten der beiden skripte beim Systemstart<br>
   `sudo update-rc.d klappezu.sh defaults`<br>
   `sudo update-rc.d dump1090.sh defaults`<br>

4. Reboot des Pi
   `sudo reboot`

5. Test ob alles geklappt hat:<br>
   `screen -ls`<br><br>
   Es sollten nun zwei Screen session angezeigt werden: dump1090 und klappezu.<br>
   Ist dies nicht der Fall steckt vermutlich der DVB-T Stick nicht im USB-Port
   
