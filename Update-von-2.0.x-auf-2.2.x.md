Vor dem Update sollte ein komplettes Datei Backup der laufenden Version erstellt werden!

Ausgehend von einer laufenden Version 2.0.x wird hier das Update auf die neuste Version 2.2.x beschrieben.
Es wird immer die aktuellste Version installiert, auch wenn zwischendurch einige Versionen übersprungen wurden.

### Vorbereitung

Redis kann einfach aus den Paketquellen installiert werden.

    ~ $ sudo apt-get install redis-server

PHPRedis muss von GitHub geholt ind kompiliert werden.

    ~ $ sudo apt-get install php5-dev
    ~ $ cd /opt
    /opt $ sudo git clone https://github.com/phpredis/phpredis.git
    /opt $ cd phpredis/
    /opt/phpredis $ sudo phpize
    /opt/phpredis $ sudo ./configure
    /opt/phpredis $ sudo make && sudo make install
    /opt/phpredis $ sudo touch /etc/php5/conf.d/500-redis.ini
    /opt/phpredis $ sudo chmod 0777 /etc/php5/conf.d/500-redis.ini
    /opt/phpredis $ echo "extension=redis.so" >> /etc/php5/conf.d/500-redis.ini

### Update durchführen

Zuerst müssen alle noch laufenden SHC Dienste gestoppt werden:

    /var/www $ sudo service shcd stop

Jetzt kann das eigentliche Update durchgeführt werden. Es wird dabei nach den Redis Verbindungsdaten gefragt, sofern ihr keine weiteren Einstellungen bei Redis getätigt habt könnt ihr alles einfach mit Enter bestätigen.
Während dem Update werden alle Daten aus den XML Dateien in die Datenbank übertragen und danach die XML Daten gelöscht. Sensoren und Sensordaten werden allerdings nicht übernommen, diese müssen nach dem Update neu eingerichtet werden.

Das Update wird wie folgt gestartet:

    /var/www/shc $ php update.php

Ist der Sensorsender bei Version 2.0 verwendet wurden muss nach dem Update der Port auf 80 geändert werden (sofern der Webserver auf Port 80 läuft):

    /var/www/shc $ php index.php app=shc -st -c

Danach muss das neue Autostart Script nach init.d kopiert werden und nach einem Neustart ist das SHC in der neuen Version 2.2.x Einsatzbereit.

    /var/www/shc $ sudo mv shcd.sh /etc/init.d/shcd
    /var/www/shc $ sudo update-rc.d shcd defaults
    /var/www/shc $ sudo reboot now
    