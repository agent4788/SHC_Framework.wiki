# _**!!Installation für die Testversion (für die Finale Version wird es noch einige änderungen geben)!!**_

Hier wird die Standard Installation unter /var/www beschrieben, sollte die Installation in anderen Pfaden erfolgen müssen alle Befehle entsprechend angepasst werden.

## Vorbereitung vor der installation:
Bevor die Installation losgehen kann müssen alle Pakete aktuell sein und git-core installiert sein. Dies wird mit den folgenden Befehlen auf der Kommandozeile erreicht:

    ~ $ sudo apt-get update
    ~ $ sudo apt-get upgrade -y
    ~ $ sudo apt-get install git-core
    ~ $ sudo apt-get install php5-common php5-cgi php5-cli php-apc
    ~ $ sudo apt-get install lighttpd
    ~ $ sudo lighty-enable-mod fastcgi
    ~ $ sudo lighty-enable-mod fastcgi-php

Durch diese Befehle wird das System aktualisiert, git, PHP und der Lighttpd Webserver installiert. Mit den letzten beiden Befehlen wird PHP 5 beim Webserver aktiviert.

***

## Basisinstallation:
### Weboberfläche
Nun kann mit der eigentlichen installation begonnen werden. In der Standardinstalation wird das SHC unter /var/www wie folgt installiert.

    ~ & cd /var/www
    /var/www $ sudo git clone https://github.com/agent4788/SHC_Framework
    /var/www $ sudo mv SHC_Framework/ shc/
    /var/www $ sudo chmod 0777 -R shc/
    /var/www $ cd shc/
    /var/www/shc $ git checkout testing
    /var/www/shc $ php shc_install.php
    /var/www/shc $ sudo chmod 0777 -R ./

Um die Anwendung zu beschleunigen und die SD Karte vor unnötig vielen Schreibzugriffen zu verschonen empfehle ich den Cache in eine Ramdisk zu verlegen. D.h. das ist ein kleiner Speicherbereich im Arbeitsspeicher der sehr schnel lesbar und schreibbar ist und dem sehr viele schreibvorgänge nichts aus machen. Damit Linux die Ramdisk beim starten des Raspberry Pi erstellt muss folgende Zeile in die /etc/fstab Datei eingetragen werden:

    tmpfs         /var/www/shc/rwf/data/cache      tmpfs   nosuid,size=5M         0       0

**Wichtig:** DIe letzte Zeile der Datei muss eine leerzeile sein!

Nach diesen Schritten ist die Weboberfläche einsatzbereit und sollte unter [http://localhost/shc?app=shc](http://localhost/shc?app=shc) erreichbar sein.

Mit dem Benutzernamen "admin" und dem Passwort "admin" kann man sich am SHC anmelden.

### Sheduler
Nachdem die Weboberfläche läuft ist es an der Zeit die Wichtigsten Dienste zu installieren/Konfigurieren.
Im ersten Step wird der Scheduler Deamon benötigt, diese sorgt für die Zeitschaltfunktionen, aktualisiert die Daten von Eingängen und benutzern zu Hause. Dieser Dienst sollte immer laufen und kann auch nur in der Hauptinstallation genutzt werden.
Der Sheduler muss nicht konfiguriert werden und kann somit sofort zum Test gestartet werden:

    /var/www/shc $ php index.php app=shc -sh

Erscheint nicht innerhalb von ca. 2 Minuten eine Fehlermeldung ist der Dienst lauffähig und der Testlauf kan mit STRG + C abgebrochen werden.

### Schaltserver

Der zweite Wichtige Dienst ist der Schaltserver, dieser Sendet die 433MHz Befele, schreinbt und liest GPIO's des Raspberry Pi. Dieser Dienst kann auf dem Raspberry Pi mit der Hauptinstallation laufen, kann aber auch auf einem separaten Raspberry Pi laufen. Im SHC können auch mehrere Schaltserver genutzt werden.
Für die Standardinstallation wird hier die Installation auf dem Raspberry Pi mit der Hauptinstallation beschrieben.

Als erstes sollte der Schaltserver mit folgendem Befehl Konfiguriert werden:

    /var/www/shc $ php index.php app=shc -ss -c

Die Serveradresse und der Port können bei der Standardeinstellung '127.0.0.1:9273' belassen werden.
Die Folgenden Einstellungen richten die Möglichkeiten des Schaltservers ein 433MHz Befehle zu senden, GPIOs zu lesen und/oder zu schreiben.

### Pilight Installieren

Ist das senden von 433MHz Befehlen aktiviert muss zuerst Pilight nach der [Anleitung](http://www.pilight.org/getting-started/installation/) auf der Projektseite installiert werden.
Zusätzlich kann in der /etc/pilight/settings.json Datei die Weboberfläche von Pilight deaktiviert werden, diese wird vom SHC geliefert.

    "webserver-enable": 0

Zusätzlich muss die sudoers Datei angepasst werden, da pilight mit root Rechten verwendet werden muss. Zuvor empfhele ich aber ein Backup der SD karte zu erstellen, bei Konfigurationsfehlern kann man sich schnell aus dem System aussperren. 

Mit folgendem Befehl wird der Editor zum vearbeiten der sudoers Datei geöffnet:

    /var/www/shc $ sudo visudo

Als letzte Zeile tragt ihr folgende Zeile in die Datei ein:

    www-data ALL = NOPASSWD:  /usr/local/bin/pilight-send

Ist das lesen und/oder schreiben von GPIOs aktiviert wird wiringpi benötigt. Mit den folgenden Befehlen wird wiringpi installiert:

    /var/www/shc $ ~
    ~ $ git clone git://git.drogon.net/wiringPi
    ~ $ cd wiringPi
    ~ $ git pull origin
    ~ $ ./build

### Autostart einrichten

Ist alles entsprechend installiert sollte man kurz testen ob der Dienst Fehlerfrei startet. Dies geschiet wie folgt:

    ~ $ cd /var/www/shc
    /var/www/shc $ php index.php app=shc -ss

Darauf hin sollte eine grün hinterlegte Meldung erscheinen die besagt das der Server läuft. Erscheint eine Fehlermeldung muss diese zuerst behoben werden.

Ist alles erfolgreich installiert und auch die Test erfolgreich durchlaufen kann der Autostart wie folgt eingerichted werden:

    /var/www/shc $ sudo mv shcd.sh /etc/init.d/shcd
    /var/www/shc $ sudo update-rc.d shcd defaults

