_**!!Installation für die Testversion (für die Finale Version wird es noch einige änderungen geben)!!**_

Hier wird die Standard Installation unter /var/www beschrieben, sollte die Installation in anderen Pfaden erfolgen müssen alle Befehle entsprechend angepasst werden.

**Vorbereitung vor der installation:**
Bevor die Installation losgehen kann müssen alle Pakete aktuell sein und git-core installiert sein. Dies wird mit den folgenden Befehlen auf der Kommandozeile erreicht:

    ~ $ sudo apt-get update
    ~ $ sudo apt-get upgrade -y
    ~ $ sudo apt-get install git-core
    ~ $ sudo apt-get install php5-common
    ~ $ sudo apt-get install lighthttpd


***

**Basisinstallation:**
Nun kann mit der eigentlichen installation begonnen werden. In der Standardinstalation wird das SHC unter /var/www wie folgt installiert.

    ~ & cd /var/www
    /var/www $ sudo git clone git@github.com:agent4788/SHC_Framework.git
    /var/www $ sudo chmod 0777 -R shc/
    /var/www $ cd shc/
    /var/www/shc $ git checkout testing
    /var/www/shc $ sudo chmod 0755 -R ./
    /var/www/shc $ sudo chown www-data:www-data -R ./

# Ramdisk erstellen

Nach diesen Schritten ist die Weboberfläche einsatzbereit und sollte unter [http://localhost/shc?app=shc](http://localhost/shc?app=shc) erreichbar sein.

***

Nachdem die Weboberfläche läuft ist es an der Zeit die Wichtigsten Dienste zu installieren/Konfigurieren.
Im ersten Step wird der Scheduler Deamon benötigt, diese sorgt für die Zeitschaltfunktionen, aktualisiert die Daten von Eingängen und benutzern zu Hause. Dieser Dienst sollte immer laufen und kann auch nur in der Hauptinstallation genutzt werden.
Der Sheduler muss nicht konfiguriert werden und kann somit sofort zum Test gestartet werden:

    /var/www/shc $ php index.php app=shc -sh

Erscheint nicht innerhalb von ca. 2 Minuten eine Fehlermeldung ist der Dienst lauffähig und der Testlauf kan mit STRG + C abgebrochen werden.

***

Der zweite Wichtige Dienst ist der Schaltserver, dieser Sendet die 433MHz Befele, schreinbt und liest GPIO's des Raspberry Pi. Dieser Dienst kann auf dem Raspberry Pi mit der Hauptinstallation laufen, kann aber auch auf einem separaten Raspberry Pi laufen. Im SHC können auch mehrere Schaltserver genutzt werden.
Für die Standardinstallation wird hier die Installation auf dem Raspberry Pi mit der Hauptinstallation beschrieben.

Als erstes sollte der Schaltserver mit folgendem Befehl Konfiguriert werden:

    /var/www/shc $ php index.php app=shc -ss -c

Die Serveradresse und der Port können bei der Standardeinstellung '127.0.0.1:9273' belassen werden.
Die Folgenden Einstellungen richten die Möglichkeiten des Schaltservers ein 433MHz Befehle zu senden, GPIOs zu lesen und/oder zu schreiben.

Ist das senden von 433MHz Befehlen aktiviert muss zuerst Pilight nach der Anleitung auf der Projektseite installiert werden.
Zusätzlich kann in der ... Datei die Weboberfläche von Pilight deaktiviert werden, diese wird vom SHC geliefert.

    konfig Pilight


zusätzlich muss die sudosers Datei angepasst werden, da pilight mit root Rechten verwendet werden muss. Zuvor empfhele ich aber ein Backup der SD karte zu erstellen, bei konfigurationsfehlern kann man sich schnell aus dem System aussperren.

    eintrag in sudosers Datei


Ist das lesen und/oder schreiben von GPIOs aktiviert wird wiringpi benötigt. Mit den folgenden Befehlen wird wiringpi installiert:

    wiringpi install

***

Ist alles entsprechend installiert sollte man kurz testen ob der Dienst Fehlerfrei startet. Dies geschiet wie folgt:

    /var/www/shc $ php index.php app=shc -ss

Darauf hin sollte eine grün Hinterlegte Meldung erscheinen die besagt das der Server läuft. Erscheint eine Fehlermeldung muss diese zuerst behoben werden.

Ist alles erfolgreich installiert und auch die Test erfolgreich durchlaufen kann der Autostart wie folgt eingerichted werden:

    autostart einrichten
