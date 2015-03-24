# Installation (Raspberry Pi)

1. Hardwareanschluss
2. Installation PHP und Webserver
3. Installation Redis und PHPRedis
4. SHC Installation
5. Sheduler Konfigurieren
5. Schaltserver Konfigurieren
6. sudoers Datei einrichten
7. wiringpi und rcswitch-pi installieren
8. Autostart einrichten

### 1. Hardwareanschluss

comming soon

### 2. Installation PHP und Webserver

Als erstes muss ein Webserver und PHP installiert werden, ich beschreibe hier wie lighttpd installiert wird, Apache oder nginx können abergenau so verwendet werden.

    ~ $ sudo apt-get update
    ~ $ sudo apt-get upgrade -y
    ~ $ sudo apt-get install git-core
    ~ $ sudo apt-get install php5-common php5-cgi php5-cli php-apc
    ~ $ sudo apt-get install lighttpd
    ~ $ sudo lighty-enable-mod fastcgi
    ~ $ sudo lighty-enable-mod fastcgi-php