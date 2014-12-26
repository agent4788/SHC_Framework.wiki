## Fehler bei den Sensoren finden
Wenn die Sensoren nicht in der Weboberfläche erscheinen kann das viele Gründe haben. Hier werden einige Ansätze erklärt wie man finden kann wo die Daten hängen bleiben.

### Sensortreiber

Als erstes sollte direkt getestet werden ob die Sensoren überhaupt richtig mit dem Raspberry Pi funktionieren, können die Daten schon nicht von der Hardware gelesen werden kann auch das SHC nichts damit machen.

**DS18x20 Sensoren:**

DS18x20 Sensoren werden wenn die Kerneltreiber nach Anleitung installiert sind nach einem neustart automatisch vom Betriebssystem erkannt wenn diese am GPIO 4 angeschlossen sind. Das lässt sich überprüfen indem man nachschaut ob die entprechenden Dateien im System vorhanden sind. Unter `/sys/bus/w1/devices/<Sensor-ID>/w1-slave` können die Sensorwerte mit einem Texteditor gelesen werden, das kann man wie folgt machen:

    ~ $ cd /sys/bus/w1/devices/
    /sys/bus/w1/devices $ ls
    28-000005ad0b64
    /sys/bus/w1/devices/ & cat 28-000005ad0b64/w1_slave
    c4 01 4b 46 7f ff 0c 10 3b : crc=3b YES
    c4 01 4b 46 7f ff 0c 10 3b t=28250

Sieht die Ausgabe so aus ist alles OK und auch das SHC wird die Sensordaten lesen können. Die Sensor ID wird natürlich abweichen, da diese für jeden Sensor anders ist.

**DHT Sensoren:**

Um DHT Sensoren lesen zu können werden zusätzliche Treiber benötigt, zusätzlich noch der Eintrag in der sudoers Datei da das lesen von DHT Sensoren root rechte benötigt. Sind die DHT Treiber wie in der Anleitung beschrieben installiert kann gleich mit dem Test fortgefahren werden. Dem Script zum auslesen der Sensordaten muss der Sensortyp und der BCMP Pin an dem der Sensor angeschlossen ist übergeben werden `dht.py <Sensor-Typ> <BCMP-Pin>`:

    $ sudo python /var/www/shc/shc/lib/external/python/dht.py 22 17
    15.4;56.4

Wird eine Fehlermeldung ausgegeben muss zuerst der Fehler behoben werden, wenn die Ausgabe wie im Beispiel aussieht ist alles in Ordnung.

**BMP Sensoren:**

Um BMP Sensoren lesen zu können werden zusätzliche Treiber benötigt, zusätzlich noch der Eintrag in der sudoers Datei da das lesen von BMP Sensoren root rechte benötigt. Sind die BMP Treiber wie in der Anleitung beschrieben installiert kann gleich mit dem Test fortgefahren werden.

    $ sudo python /var/www/shc/shc/lib/external/python/bmp.py
    15.4;1012;860


Wird eine Fehlermeldung ausgegeben muss zuerst der Fehler behoben werden, wenn die Ausgabe wie im Beispiel aussieht ist alles in Ordnung.

### Sensorsender
Können alle Sensoren von Hand ausgelesen werden, aber die Sensoren werden im SHC trotzdem nicht angezeigt kann der Fehler auch am Sensorsender liegen.

Um sicher zu stellen das die Sensordaten gelesen werden können kann der Sensorsender im Debug Modus gestartet werden. In diesem Modus wird vor dem senden an der Sensorempfänger das komplette Protokoll ausgegeben:

    $ sudo service shcd stop
    $ cd /var/www/shc
    /var/www/shc $ php index.php app=shc -st -d
    