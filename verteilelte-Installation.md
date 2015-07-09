Das SHC kann auch auf verschiedenen Raspberry Pi´s, anderen SBC's oder Servern mit Linux installiert werden. Hier wird das Prinzip erklärt und was dabei zu beachten ist.

### Grundlegendes
Das SHC ist so aufgebaut das nur die Funktionen, die direkt auf die Hardware zugreifen auf einem Raspberry Pi laufen müssen. Das sind der Schaltserver (benötigt die GPIO's) und der Sensorsender (Transmitter, der Sensordaten über die an den GPIO's angeschlossenen Sensoren liest).
Alle anderen Funktionen können auch auf jedem anderen Linux PC/Server oder SBC laufen.

### Installation der Weboberfläche
Die installation der Weboberfläche erfolgt wie in der [[Grundinstallation|Installation]] beschrieben. Auch der Sheduler welcher die Datenaktualisierung und Zeitfunktionen übernimmt muss auf dem System laufen auf dem die Weboberfläche läuft. Sollte der Sensorempfänger verwendet werden muss auch dieser auf dem gleichen System wie die Weboberfläche laufen. Beide Dienste greifen direkt auf die Datenhaltung im SHC zu und können daher nicht einzeln verwendet werden. Die restlichen Dienste können je nach bedarf aktiviert werden, wobei zu beachten ist das die Dienste die an einen Raspberry Pi gebunden sind mit diversen Fehlermeldungen wieder abstürzen sofern des System kein Raspberry Pi ist.

Im folgenden noch einmal kurz die Kommandozeilenbefehle die nötig sind um nur die Weboberfläche und den Sheduler zu installieren:

**Vorbereitung**

    ~ $ sudo apt-get update
    ~ $ sudo apt-get upgrade -y
    ~ $ sudo apt-get install git-core
    ~ $ sudo apt-get install php5-common php5-cgi php5-cli php-apc
    ~ $ sudo apt-get install lighttpd
    ~ $ sudo lighty-enable-mod fastcgi
    ~ $ sudo lighty-enable-mod fastcgi-php

**SHC installieren und schaltserver deaktivieren**

    ~ & cd /var/www
    /var/www $ sudo git clone https://github.com/agent4788/SHC_Framework
    /var/www $ sudo mv SHC_Framework/ shc/
    /var/www $ sudo chmod 0777 -R shc/
    /var/www $ cd shc/
    /var/www/shc $ php shc_install.php
    /var/www/shc $ sudo chmod 0777 -R ./
    /var/www/shc $ php index.php app=shc -ss -c

Mit dem letzen Befehl wird die Konfiguration vom Schaltserver aufgerufen, der in der ersten Abfrage einfach auf nein gesetzt wird. Das Einrichten der Ramdisk für den Cache ist Optional und identisch mit der Grundinstallation, daher wird das hier nicht nochmal beschrieben.

**Autostart einrichten**

    /var/www/shc $ sudo mv shcd.sh /etc/init.d/shcd
    /var/www/shc $ sudo update-rc.d shcd defaults

### verteilelte installation
comming soon