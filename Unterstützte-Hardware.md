hier findest du eine Übersicht über die Hardware die mit dem SHC verwendet werden kann

## SHC Master Server
* Raspberry Pi mit Raspbian
* Banana Pi
* alle Linux PC's die mindestens PHP 5.5, Redis-Server ab Version 2.4 unterstützen und 256MB Ram oder mehr haben

## SHC Slave
### -> Schaltserver
**Raspberry Pi, Banana Pi (mit rcswitchpi)**
* Elro AB440
* Brennenstuhl RCS 1000 N
* alle Elro AB440 kompatiblen Funksteckdosen

**Raspberry Pi, Banana Pi (mit pilight)**
* [siehe pilight "supported devices"](http://wiki.pilight.org/doku.php/devices)

**Arduino (mit RCSwitch) [identisch mit rcswitchpi]**
* Elro AB440
* Brennenstuhl RCS 1000 N
* alle Elro AB440 kompatiblen Funksteckdosen

### -> Sensortransmitter
**Raspberry Pi, Banana Pi**
* [DS18x20](https://github.com/agent4788/SHC_Framework/wiki/Sensoren#ds18x20)
* [DHT 11/22](https://github.com/agent4788/SHC_Framework/wiki/Sensoren#dht1122-am2302)
* [BMP 085/180](https://github.com/agent4788/SHC_Framework/wiki/Sensoren#bmp085180)

**Arduino**
* DS18x20
* DHT 11/22
* BMP 085/180
* LDR (Lichtsensor)
* Hygrometer (Feuchtigkeitssensor)
* Regensensor

### -> Sonstiges
**Fritz!Box**
* auslesen verschiedener Statusdaten
* AVM FRITZ!DECT 200 Intelligente Steckdose (nur in Verbindung mit einer Kompatiblen Fritz!Box)
* AVM FRITZ!Powerline 546E Intelligente Steckdose (nur in Verbindung mit einer Kompatiblen Fritz!Box)

**Edimax (Support geplant)**
* Edimax SP-1101W Smart Plug WLAN Steckdose (nur Schalten mit Rückmeldung)
* Edimax SP-2101W Smart Plug WLAN Steckdose (Schalten mit Rückmeldung und messen der Leistungsaufnahme)