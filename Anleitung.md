# Kurzanleitung Klappezu

1. dump9012 installieren (siehe http://www.satsignal.eu/raspberry-pi/dump1090.html)
2. requests installieren: `sudo apt-get install python-requests`
3. screen installieren: `sudo apt-get install screen`
4. Testen:<br>
   Starten des Servers: `dump1090 --interactive --net --aggressive --enable-agc`<br>
   Browser öffnen: `http://ip_des-pi:8080`<br>
   Jetzt sollte eine Googlekarte mit den Flugzeugen die empfangen werden erscheinen.<br>
5. Wenn allse geklappt hat: Skript von DO1EH auf pi kopieren (Github)
6. Parameter im Skript einstellen wann die Fenster geschlossen weden sollen:<br>
  `sudo nano klappezu.py`<br>
  Relativ weit oben kann man folgendes anpassen:<br>
  Maximale Höhe die ein Flugzeug fliegen darf<br>
  Richtung in die die Flieger fliegen dürfen<br>
  Koordinatenquadrat (oben rechts, unten links). Einfach in googlemaps irgendwohin klicken und die
  Koordianten copy und pasten:<br> 

