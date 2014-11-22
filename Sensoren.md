## folgende Sensoren werden durch das SHC unterstützt:
* DS18B20, DS18S20, DS1820 [Temperatur] {Raspberry Pi, Arduino}
* DHT 11, DHT 22, AM2302 [Temperatur, Luftfeuchte] {Raspberry Pi, Arduino}
* BMP 085, BMP 180 [Temperatur, Lufdruck, Standorthöhe] {Raspberry Pi, Arduino}
* Hygrometer (Analog) [Feuchtigkeit] {Arduino}
* Rain Sensor (Analog) [Feuchtigkeit] {Arduino}
* LDR (Analog) [Lichtstärke] {Arduino}

## Sensor Empfänger aktivieren/konfigurieren
Um Sensordaten im SHC zu verwenden muss zuerst der Sensor Empfänger aktivieren/konfigurieren werden. Der Sensor empfänger bekommt von allen möglcihen Datenquellen die Sensordaten per UDP gesendet. 
Das SHC selbst liefert 2 Dienste mit die Sensordaten vom Raspberry Pi und vom Arduino an den Sensor Empfänger senden. Es können aber auch Sensordaten aus anderen Quellen kommen dazu muss die Schnittstelle wie in der Schnittstellenbeschreibung eingehaltenwerden.

Um den Sensor Empfänger zu aktivieren muss die Koniguration des Sensor Empfängers mit folgendem Befehl aufgerufen werden:

    php index.php app=shc -sr -c

Im Folgenden werden einige Konfigurationsdaten abgefragt. Ist das autostart Script bereits aktiviert startet der Dienst auch mit dem nächsten Neustart des Raspberry Pi automatisch.

## Sensoren am Raspberry Pi
Sollen Sensordaten vom Raspberry Pi verwendet werden muss zuerst der Sensor Sender aktiviert werden, dazu muss die Konfiguration aufgerufen werden bei der auch der Dienst aktiviert werden kann.

    php index.php app=shc -st -c

Im Folgenden werden einige Konfigurationsdaten abgefragt. Ist das autostart Script bereits aktiviert startet der Dienst auch mit dem nächsten Neustart des Raspberry Pi automatisch. Wichitig ist das die Sensor Punkt ID eindutig im gesamten Netzwerk ist, sonst können sich verschiedene Sensordaten überschreiben.

### DS18x20
Das auslesen von DS18x20 Sensoren wird direkt vom Kernel untersützt. Es müssen lediglich die Kernel Module aktiviert werden. Dazu muss in die Datei /etc/modules eingetragen werden. Mit 

   sudo nano /etc/modules

wird der Editor geöffnet, in der datei muss dann folgendes eingetragen werden:

   w1-gpio
   w1-therm

Nach dem speichern undeinem neustart des Raspberry Pi werden die Sensoren vom Sensor Sender Dienst automatisch erkannt und an den Sensor Empfänger gesetdet. Die neu erkannten Sensoren werden dann unter Raumlose Elemente in Verwaltung der schaltbaren Elemente angezeigt.

### DHT11/22 AM2302

### BMP085/180

