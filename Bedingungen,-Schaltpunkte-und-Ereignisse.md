### Bedingungen
Bedingungen schränken Schaltpunkte und Ereignisse auf durch die einzelnen Bedingungen vorgegebene Zustände ein. Ist ein Schaltpunkt oder ein Ereignis zur ausführung begreit werden zusätzlich die Bedingungen abgefragt. Trifft also ein Schaltpungt gerade zu, aber eine Bedingung nicht (z.B.: Temperatur muss über 25°C sein) wird der Schaltpunkt nicht ausgeführt. Bedingungen in sich sind ODER Verknüpft und Bedingungen untereinander sind UND Verküpft.

**folgende Bedingen stehen im SHC zur verfügung:**
* Datumsbereich (z.B.: zwischen 15.05. und 15.10.)
* Tag der Woche (z.B.: zwischen Mittwoch und Samstag)
* Zeit des Tages (z.B.: zwischen 15:00 und 18:00 Uhr)
* Tag (zwischen Sonnenaufgang und Sonnenuntergang) [errechnete Uhrzeiten]
* Nacht(zwischen Sonnenuntergang und Sonnenaufgang) [errechnete Uhrzeiten]
* Benutzer ist zu Hause
* Niemand ist zu Hause
* Temperatur größer als
* Temperatur kleiner als
* Luftfeuchte größer als
* Luftfeuchte kleiner als
* Feuchtigkeit größer als
* Feuchtigkeit kleiner als
* Lichtstärke größer als
* Lichtstärke kleiner als

### Schaltpunkte
Mit mit Schaltpunkten werden Zeitpunkte definiert zu denen ein schaltbares Element (Funktsteckdose, GPIO und/oder WOL sowie Aktivitäten und Countdowns) ein oder aus geschalten wird. Schaltpunkte können durch Bedingungen auf bestimmte zustände eingegrenzt werden. Die Einstellung der Zeiten funktioniert so wie unter Unix ein Cornjob konfiguriert wird, durch die Grafikoberfläche wird die Eingabe jedoch deutlich vereinfacht.

### Ereignisse
Ereignisse überachen Zustandsänderungen (z.B.: ein Benutzer kommt nach Hause). Bei Ereignissen können schaltbare Elemente definiert werden (Funktsteckdose, GPIO und/oder WOL sowie Aktivitäten und Countdowns) welche beim eintreten des Ereignisses angesteuert werden. Bei jedem Ereigniss kann eine Sperrzeit eingestellt werden welche nach einem Auslösevorgang verstreichen muss bis das Ereignis erneut ausgeführt wird.

**folgende ereignisse stehen im SHC zur verfügung:**
* Eingang wechselt von 0 auf 1
* Eingang wechselt von 1 auf 0
* ein Benutzer kommt nach Hause
* ein Benutzer geht von zu Hause weg
* Temteratur steigt über einen definierten Wert
* Temteratur fällt unter einen definierten Wert
* Luftfeuchte steigt über einen definierten Wert
* Luftfeuchte fällt unter einen definierten Wert
* Feuchtigkeit steigt über einen definierten Wert
* Feuchtigkeit fällt unter einen definierten Wert
* Lichtstärke steigt über einen definierten Wert
* Lichtstärke fällt unter einen definierten Wert