Nachdem ihr nun wisst wie man eigene Seiten erstellt, werde ich hier noch erklären wie man die Startseite um eigene Tabs werweitern kann.

Um die Startseite selbst zu erweitern müsst ihr das Template der [Index Seite](https://github.com/agent4788/SHC_Framework/blob/development/shc/data/commands/web/templates/indexpage.html) bearbeiten.
Wollt ihr ein neues Tab einfügen müsst ihr in der Ungeordneten Liste (`<ul></ul>`) ein neues Listenelement (`<li></li>`) mit einem Link (`<a/>`) erstellen. Dabei gibt es 2 Möglichkeiten. 

### Tab mit Inhalt direkt auf der Startseite

Die erste ist den Inhalt des Tabs direkt in der Starseite mit ein zu betten. Dazu muss ein Div Container (`<div></div>`) im HTLM Body erstellt weden mit einer eindeutigen ID. Diese ID muss dann im href Attribut mit vorgestellter # angegeben werden.

**Beispiel:**

`<li><a href="#neuer_tab">Tab Name</a></li>`

    <div id="neuer_tab">
        <h1>Hallo eigener Tab</h1>
    </div>

### Tab mit extenem Inhalt 

Auch hier muss zuest ein Listeneintrag vorgenommen werden, aber diesmal mit einem Link.

**Beispiel:**

`<li><a href="index.php&app=shc&ajax=ownIndexTab">Tab Name</a></li>`

Mehr ist nicht notwendig für die Enbindung auf der Startseite, wird das Tab Aktiviert lädt jQuery automatisch den Inhalt des Tabs per Ajax nach. In diesem fall würde nach der OwnIndexTabAjax.class.php Klasse/Datei gesucht werden.