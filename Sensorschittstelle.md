# Achtung: Mit Version 2.2 ändert sich die Schnittstelle komplett

### Das Sensor Protokoll des SHC
Der Sensorempfänger kann nicht nur von den SHC eigenen Diensten Sensordaten empfangen, sonder praktisch aus jeder beliebigen Quelle. Daüfr wird ein sehr einfaches Protokoll verwendet so das es in den meisten Programmiersprachen sehr einfach zu implementieren sein sollte.

Der Sensorempfänger läuft als UDP Server und wartet auf Daten aus den Sensorquellen. Die IP und der Port lassen sich über die Konfiguration des Dienstes ganz einfach einstellen:

    $ php index.php app=shc -sr -c

Um Sensordaten an den Sensorempfänger zu schicken muss lediglich ein JSON Objekt erzeugt werden und dies Base64 encodiert an den Empfänger per UDP gesendet werden. Der Empfänger nimmt die Daten ohne rückmeldung an und speichert diese automatisch wie alle anderen Daten in den Speicherstrukturen.

**Das Protokoll**

    {
        "sensorPointId" : [Integer: 0 - 998 | Eindeutige ID für den Sensor Punkt],
        "sensorTypeId" : [Integer: 1 - 6 | Typ Konstante, sagt dem Empfänger um was für einen Sensor es sich handelt],
        "sensorId" : [Integer: 0 - 999 | Eindeutige ID für den Sensor (wird die doppelt verwendet überschreiben sich die Sensoren gegenseitig)],
        "sensorValues" : [JSON Objekt | je nach Typ unterschiedlich]
    }

**Unterstützte Sensoren und IDs**

* DS18B20, DS18S20, DS1820 => Typ '1'
* DHT11, DHT22, AM2302 => Typ '2'
* BMP085, BMP160 => Typ '3'
* Regensensor => Typ '4' (Analogwert zwischen 0 und 1023 erwartet)
* Feuchtigkeitssensor => Typ '5' (Analogwert zwischen 0 und 1023 erwartet)
* Lichtsensor => Typ6' (Analogwert zwischen 0 und 1023 erwartet)

**Beispiel Daten eines BMP085 an das SHC senden**

    {
        "sensorPointId" : 10,
        "sensorTypeId" : 3,
        "sensorId" : 5,
        "sensorValues" :
        {
            "temp" : "21.5",
            "press" : "1021",
            "alti" : "820"
        }
    }

Für die Sensorpunkt ID und Sensor ID gilt wie bei den SHC eigenen Diensten das diese im Sensornetz Eindeutig sein müssen. Die Sensor Typ ID gibt den Typ des Sensors an und damit wie die Daten im SHC verarbeitet werden und wie diese in der Oberfläche behandelt werden.

**einfaches Beispielscript**

    //Socket erstellen
    $socket = socket_create(AF_INET, SOCK_DGRAM, SOL_UDP);
    
    //Socket verbinden
    $connected = @socket_connect($socket, $host, $port);
    if ($socket === false || $connected == false) {
         throw new \Exception('UDP Verbindung zu "' . $host . ':' . $port . '" fehlgeschalgen', 1);
    }
    
    //Daten zum senden vorbereiten
    $data = array(
        'succsess' => true,
        'sensorPointId' => RWF::getSetting('shc.sensorTransmitter.pointId'),
        'sensorTypeId' => 3,
        'sensorId' => SensorEditor::getInstance()->getBMPsensorId(),
        'sensorValues' => array(
            'temp' => $values['temp'],
            'press' => $values['press'],
            'alti' => $values['alti']
        )
    );
    
    //JSON Objekt erstellen, encodieren und senden
    $package = base64_encode(json_encode($data);
    socket_send($socket, $package, strlen($package), MSG_EOR);
    
    //Verbindung trennen
    socket_close($socket);

### Beispiele für alle Sensortypen

**DS18x20**

    {
        "sensorPointId" : 10,
        "sensorTypeId" : 1,
        "sensorId" : 5,
        "sensorValues" :
        {
            "temp" : "21.5"
        }
    }

Die Sensorwerte werden in °C angegeben.

**DHT11, DHT22, AM2302**

    {
        "sensorPointId" : 10,
        "sensorTypeId" : 1,
        "sensorId" : 5,
        "sensorValues" :
        {
            "temp" : "21.5",
            "hum" : "56.0"
        }
    }

Die Sensorwerte werden in °C und % angegeben.

**BMP085, BMP160**

    {
        "sensorPointId" : 10,
        "sensorTypeId" : 3,
        "sensorId" : 5,
        "sensorValues" :
        {
            "temp" : "21.5",
            "press" : "1021",
            "alti" : "820"
        }
    }
Die Sensorwerte werden in °C, mhPa und m angegeben.

**Regensensor, Hygrometer, LDR**

    {
        "sensorPointId" : 10,
        "sensorTypeId" : 1,
        "sensorId" : 5,
        "sensorValues" :
        {
            "value" : "21.5"
        }
    }

Die Werte müssen als Digits zwischen 0 und 1023 angebeneb werden (z.B.: 8bit Analogeingang)
