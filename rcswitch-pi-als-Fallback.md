Um die Rückwärtskombatibilität zu gewährleisten ist es weiterhin möglich rcswitch-pi zum senden zu verwenden. Zudem musste ich feststellen das mit pilight einige meiner Elro Funksteckdosen nicht mehr schalten, mit rcswitch-pi schon.

### rcswitch-pi Installation
Zuerst muss rcswitch-pi heruntergeladen und kompiliert werden. Dies wird mit den folgenden Befehlen realisiert:

    ~ $ cd /opt
    /opt $ sudo git clone https://github.com/r10r/rcswitch-pi.git
    /opt $ cd rcswitch-pi
    /opt/rcswitch-pi $ sudo make


Nach der installation von rcswitch-pi muss noch die sudoers Dae angepasst werden damit der send Befehl auch über die Weboberfläche verwendet werden kann. Beschrieben wird die anpassung im Artikel [[sudoers Datei anpassen|sudoers Datei anpassen]].

### konfiguration von Funksteckdosen die mit rcswitch-pi geschalten werden sollen
Beim erstellen/bearbeiten von Funksteckdosen muss wie gewohnt aud den alten Versionen der Systemcode in Form von 10101 angegeben werden, der Gerätecode mit 1 - 5 für A - E. Als Protokoll muss "Elro mit rcswitch-pi" gewählt werden. Dies ist auch kein pilight Protokoll und wird ohne installietes rcswitch-pi nicht Funktionieren. 
