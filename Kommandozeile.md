Ab Version 2.2 können die Schaltfunktionen des SHC auch über die Kommandozeile genutzt werden. So kann man aus Skripten heraus die auf dem Raspberry Pi laufen Funktionen des SHC nutzen und hat immer den aktuellen Status dieser Elemente.

Mit dem folgenden Befehl werden alle schaltbaren Elemente aufgelistet, mit der Zugehörigen ID kann dann das Element geschaltet werden.

    php index.php app=shc -sw -l

Die Ausgabe sieht dann wie folgt aus:

    ***********************************************************************************************
    *  ID * Name **********************************************************************************
    *  30 * Arduino GPIO                                                                          *
    *  21 * Neustart                                                                              *
    *  12 * Shutdown                                                                              *
    *  27 * Test (Schreibtisch)                                                                   *
    *  25 * Test 123                                                                              *
    *  29 * Test Activity                                                                         *
    ***********************************************************************************************

Um nun zum Beispiel die Test Activity ein zu schalten muss der Befehl wie folgt aussehen:

    php index.php app=shc -sw id=29 --on

zum ausschalten:

    php index.php app=shc -sw id=29 --off

und zum Umschalten:

    php index.php app=shc -sw id=29 --toggle

Beim Umschalten wird der jeweils dem SHC bekannte zustand umgekehrt, ist die Aktivität als an wird sie aus geschaltet.

