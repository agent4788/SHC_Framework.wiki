Der Sensorempfänger nimmt Sensordaten an und bereitet sie für die Anzeige und Auswertung im SHC vor. Diese Schnittstelle wird vom Sensorsender und den Arduino Sensorpunkten genutzt, kann aber auch für andere Quellen verwendet werden. Um die Schnittstelle zu verwenden muss lediglich eine HTTP URL aufgerufen werden.

### Grundlegendes:
Jeder Sensor muss einem Sensorpunkt zugewiesen werden, der Sensorpunkt gruppiert die Sensoren um sie besser einem Standort zuordnen zu können. Jeder Sensorpunkt muss eine System weit eindeutige ID haben die zwischen 1 und 999 liegt. 

Jeder Sensor muss eine System weit Eindeutige ID erhalten (2 gleiche IDs auf verschiedenen Sensorpunkten geht nicht). Bei DS18x20 Sensoren wird automatisch die Hexadezimale Sensor ID verwendet, alle anderen Sensoren müssen beim Konfigurieren eine ID erhalten.

**Folgende Sensoren werden vom SHC unterstützt:**
* DS18x20 (TYP 1)
* DHT11/22 (Typ 2)
* BMP085/180 (Typ 3)
* Regensensor {Analog} (Typ 4)
* Hygrometer {Analog} (Typ 5)
* Lichtsensor (LDR) {Analog} (Typ 6)

Die Regensenoren, Hygrometer und Lichtsensoren werden (in Version 2.2) nur über den Arduino unterstützt. Die Unterstützung dieser Sensoren am Raspberry Pi folgt mit Version 2.4 über die MCP3002, MCP3008 oder MCP3208 Chips.

### Daten eines DS18x20 Sensors an das SHC Senden:
Um die Daten eines DS18x20 Sensors an das SHC zu senden müssen die Sensor Punkt ID, die Sensor ID, der Typ (beim DS18x20 Sensor Typ 1) und die Sensorwerte als GET URL zusammengesetzt werden und per HTTP gesendet werden.

**Beispiel:**
* Sensor Punkt ID: spid=1 (Zahl zwischen 1 und 999)
* Sensor ID: sid=28-ab08de9275 (DS18x20 Hex ID)
* Typ: type=1 (Typ, fest vorgegeben)
* Temperatur: v1=28.5 (Sensorwert 1, hier die Temperatur)

Die URL sieht dann so aus:

    index.php?app=shc&a&ajax=pushsensorvalues&spid=1&sid=28-ab08de9275&type=1&v1=28.5

Wird die URL per HTTP an den SHC Master gesendet, wird die Anfrage mit einer Ziffer zwischen 1 und 4 beantwortet:
1 -> Daten erfolgreich gespeichert
2 -> fehlender Parameter
3 -> speichern Fehlgeschlagen
4 -> ungültiger Sensortyp

Kommt also eine 1 zurück sind die Daten gespeichert und können im SHC abgerufen werden. Neu erkannte Sensoren werden unter Raumlose Elemente angezeigt bis Sie Konfiguriert wurden.

### Daten eines DHT11/22 Sensors an das SHC Senden:
**Beispiel:**
* Sensor Punkt ID: spid=1 (Zahl zwischen 1 und 999)
* Sensor ID: sid=1 (Zahl zwischen 1 und 998)
* Typ: type=2 (Typ, fest vorgegeben)
* Temperatur: v1=28.5 (Sensorwert 1)
* Luftfeuchte: v2=56.8 (Sensorwert 2)

Die URL sieht dann so aus:

    index.php?app=shc&a&ajax=pushsensorvalues&spid=1&sid=1&type=2&v1=28.5&v2=56.8

### Daten eines BMP085/180 Sensors an das SHC Senden:
**Beispiel:**
* Sensor Punkt ID: spid=1 (Zahl zwischen 1 und 999)
* Sensor ID: sid=2 (Zahl zwischen 1 und 998)
* Typ: type=3 (Typ, fest vorgegeben)
* Temperatur: v1=28.5 (Sensorwert 1)
* Luftdruck: v2=1011.37 (Sensorwert 2)
* Standorthöhe: v3=340.5 (Sensorwert 3)

Die URL sieht dann so aus:

    index.php?app=shc&a&ajax=pushsensorvalues&spid=1&sid=2&type=3&v1=28.5&v2=1011.37&v3=340.5

### Daten eines Regensensors an das SHC Senden:
**Beispiel:**
* Sensor Punkt ID: spid=1 (Zahl zwischen 1 und 999)
* Sensor ID: sid=3 (Zahl zwischen 1 und 998)
* Typ: type=4 (Typ, fest vorgegeben)
* Analogwert: v1=512 (Sensorwert 1) [zwischen 0 und 1023]

Die URL sieht dann so aus:

    index.php?app=shc&a&ajax=pushsensorvalues&spid=1&sid=3&type=4&v1=512

### Daten eines Hygrometers an das SHC Senden:
**Beispiel:**
* Sensor Punkt ID: spid=1 (Zahl zwischen 1 und 999)
* Sensor ID: sid=4 (Zahl zwischen 1 und 998)
* Typ: type=5 (Typ, fest vorgegeben)
* Analogwert: v1=512 (Sensorwert 1) [zwischen 0 und 1023]

Die URL sieht dann so aus:

    index.php?app=shc&a&ajax=pushsensorvalues&spid=1&sid=4&type=5&v1=512

### Daten eines Lichtsensors an das SHC Senden:
**Beispiel:**
* Sensor Punkt ID: spid=1 (Zahl zwischen 1 und 999)
* Sensor ID: sid=5 (Zahl zwischen 1 und 998)
* Typ: type=6 (Typ, fest vorgegeben)
* Analogwert: v1=512 (Sensorwert 1) [zwischen 0 und 1023]

Die URL sieht dann so aus:

    index.php?app=shc&a&ajax=pushsensorvalues&spid=1&sid=5&type=6&v1=512

### Sensorpunkt Spannung an das SHC Senden:
**Beispiel:**
* Sensor Punkt ID: spid=1 (Zahl zwischen 1 und 999)
* Typ: type=999 (Typ, fest vorgegeben)
* Spannung: v1=5.00 (Sensorpunktspannung in V) [zwischen 0.0 und 1000.0]

Die URL sieht dann so aus:

    index.php?app=shc&a&ajax=pushsensorvalues&spid=1&type=999&v1=3.75