# Blog 1.0.2

Blog für deine Webseite. Erweiterung für Yellow. Entwickelt von Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Bildschirmfoto" /></p>

## Wie man eine Erweiterung installiert

[ZIP-Datei herunterladen](https://github.com/annaesvensson/yellow-blog/archive/refs/heads/main.zip) und in dein `system/extensions`-Verzeichnis kopieren. [Weitere Informationen zu Erweiterungen](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md).

## Wie man ein Blog benutzt

Das Blog ist auf deiner Webseite vorhanden als `http://website/blog/`. Um eine neue Blogseite hinzuzufügen, erstelle eine neue Datei im Blogverzeichnis. Ganz oben auf einer Seite kannst du `Published` und andere [Seiteneinstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#einstellungen-seite) festlegen. Datumsangaben erfolgen im Format JJJJ-MM-TT. Das Veröffentlichungsdatum wird zur Sortierung der Blogseiten verwendet. Mit `Tag` kann man ähnliche Seiten gruppieren. Du kannst `[--more--]` benutzen, um an der gewünschten Stelle einen Seitenumbruch zu erzeugen.

Falls du Blogseiten im [Webbrowser](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md) bearbeiten möchtest, kannst du das auf deiner Webseite machen unter `http://website/edit/blog/`. Falls du Blogseiten in einem [Texteditor](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md) bearbeiten möchtest, schau dir das `content/3-blog`-Verzeichnis an. Hier sind ein paar Tipps. Ganz oben auf einer Seite kannst du `Title` und andere [Seiteneinstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#einstellungen-seite) ändern. Darunter kannst du Text und Bilder ändern. [Weitere Informationen zu Textformatierung](https://github.com/annaesvensson/yellow-markdown/tree/main/readme-de.md).

## Wie man ein Blog anpasst

Du kannst das Aussehen deiner Webseite mit HTML und CSS anpassen. Das HTML für die Blogstartseite kann man in der Datei `system/layouts/blog-start.html` anpassen, das CSS kann man im aktuellen Theme anpassen. [Weitere Informationen zu HTML und CSS](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#wie-man-html-und-css-anpasst).

## Wie man Bloginformationen anzeigt

Du kannst Abkürzungen verwenden, um Informationen über das Blog anzuzeigen:

`[blogauthors]` für eine Liste der Autoren  
`[blogtags]` für eine Liste der Tags  
`[blogyears]` für eine Liste der Jahre  
`[blogmonths]` für eine Liste der Monate  
`[blogpages]` für eine Liste von Seiten, veröffentlichte Reihenfolge  

Die folgenden Argumente sind verfügbar:

`StartLocation` = Ort der Blogstartseite, `auto` für automatische Erkennung  
`ShortcutEntries` = Anzahl der Einträge pro Abkürzung, 0 für unbegrenzt  
`FilterTag` = Seiten mit bestimmten Tag anzeigen, nur bei `[blogpages]`  

## Beispiele

Inhaltsdatei fürs Blog:

    ---
    Title: Blog-Beispielseite
    Published: 2020-04-07
    Author: Anna Svensson
    Layout: blog
    Tag: Beispiel
    ---
    Das ist eine Beispielseite.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut 
    labore et dolore magna pizza. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris 
    nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit 
    esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt 
    in culpa qui officia deserunt mollit anim id est laborum.

Inhaltsdatei fürs Blog, mit Seitenumbruch:

    ---
    Title: Fika ist gut für dich
    Published: 2020-06-01
    Author: Anna Svensson
    Layout: blog
    Tag: Beispiel, Kaffee
    ---
    Fika ist ein schwedischer Brauch. Es ist eine Kaffeepause, bei der Menschen  
    bei einer Tasse Kaffee oder Tee zusammenkommen. Das kann mit Arbeitskollegen  
    sein oder du lädst Freunde dazu ein. Fika ist ein so bedeutender Teil vom 
    schwedischen Alltag, dass es sowohl als Verb als auch als Nomen verwendet  
    wird. Wie oft machst du Fika? [--more--]

    [image photo.jpg "Dies ist ein Beispielbild"]

Inhaltsdatei mit Bloginformationen:

    ---
    Title: Übersicht
    ---
    ## Seiten

    [blogpages]

    ## Tags

    [blogtags]

Liste mit Seiten anzeigen, unterschiedliche Anzahl Einträge:

    [blogpages /blog/ 0]
    [blogpages /blog/ 3]
    [blogpages /blog/ 10]

Liste mit Seiten anzeigen, mit einem bestimmten Tag:

    [blogpages /blog/ 0 Kaffee]
    [blogpages /blog/ 0 Milch]
    [blogpages /blog/ 0 Beispiel]

Links zum Blog erstellen:

    [Siehe alle Seiten](/blog/)
    [Siehe Seiten von 2020](/blog/published:2020/)
    [Siehe Seiten von Anna Svensson](/blog/author:anna-svensson/)
    [Siehe Seiten über Kaffee](/blog/tag:kaffee/)
    [Siehe Blog-Beispielseite](/blog/blog-beispielseite)

Blogadresse in den Systemeinstellungen festlegen, URL wird automatisch erkannt:

    BlogStartLocation: auto
    BlogNewLocation: @title

Blogadresse in den Systemeinstellungen festlegen, URL mit Veröffentlichungsdatum:

    BlogStartLocation: /blog/
    BlogNewLocation: /blog/@date/@title

Blogadresse in den Systemeinstellungen festlegen, URL mit Unterverzeichnis für jedes Jahr:

    BlogStartLocation: /blog/
    BlogNewLocation: /blog/@year/@title

## Einstellungen

Die folgenden Einstellungen können in der Datei `system/extensions/yellow-system.ini` vorgenommen werden:

`BlogStartLocation` = Ort der Blogstartseite, `auto` für automatische Erkennung  
`BlogNewLocation` = Ort für neue Blogseiten, [unterstützte Platzhalter](#einstellungen-placeholders)  
`BlogFilePrefix` = Veröffentlichungsdatum als numerisches Präfix benutzen, 1 oder 0  
`BlogShortcutEntries` = Anzahl der Einträge pro Abkürzung, 0 für unbegrenzt  
`BlogPaginationLimit` = Anzahl der Einträge pro Seite, 0 für unbegrenzt 

<a id="einstellungen-placeholders"></a>Die folgenden Platzhalter für neue Blogseiten werden unterstützt:

`@title` = Seitentitel  
`@author` = Autor der Seite  
`@tag` = Tag zur Kategorisierung der Seite  
`@timestamp` = Veröffentlichungsdatum der Seite als Zeitstempel  
`@datetime` = Veröffentlichungsdatum der Seite, JJJJ-MM-TT SS:MM:SS Format  
`@date` = Veröffentlichungsdatum der Seite, JJJJ-MM-TT Format  
`@year` = Veröffentlichungsjahr der Seite  
`@month` = Veröffentlichungsmonat der Seite  
`@day` = Veröffentlichungstag der Seite  

<a id="einstellungen-files"></a>Die folgenden Dateien können angepasst werden:

`content/shared/page-new-blog.md` = Inhaltsdatei für neue Blogseite  im [Webbrowser](https://github.com/annaesvensson/yellow-edit/tree/main/readme-de.md)  
`system/layouts/blog-start.html` = Layoutdatei für die Blogstartseite  
`system/layouts/blog.html` = Layoutdatei für individuelle Blogseite  
