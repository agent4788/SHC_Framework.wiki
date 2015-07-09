Um die Rückwärtskompatibilität zu gewährleisten ist es weiterhin möglich rcswitch-pi zum senden zu verwenden. Zudem musste ich feststellen das mit Pilight einige meiner Elro Funksteckdosen nicht mehr schalten, aber mit rcswitch-pi schon.

### rcswitch-pi Installation
Zuerst muss rcswitch-pi heruntergeladen und kompiliert werden. Dies wird mit den folgenden Befehlen realisiert:

    ~ $ cd /opt
    /opt $ sudo git clone https://github.com/r10r/rcswitch-pi.git
    /opt $ cd rcswitch-pi
    /opt/rcswitch-pi $ sudo make


Nach der installation von rcswitch-pi muss noch die sudoers Datei angepasst werden damit der Sendebefehl auch über die Weboberfläche verwendet werden kann. Beschrieben wird die Anpassung im Artikel [[sudoers Datei anpassen|sudoers Datei anpassen]].

### Konfiguration von Funksteckdosen die mit rcswitch-pi geschaltet werden sollen
Beim erstellen/bearbeiten von Funksteckdosen muss wie gewohnt aus den alten Versionen der Systemcode in Form von 10101 angegeben werden, der Gerätecode mit 1 - 5 für A - E. Als Protokoll muss "Elro mit rcswitch-pi" gewählt werden. Dies ist auch kein pilight Protokoll und wird ohne installiertes rcswitch-pi nicht funktionieren. 
