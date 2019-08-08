
## Mindestanforderung

* Die Daten beinhalten die Ausgaben je Artikel einer akademischen Einrichtung für die Veröffentlichung in kostenpflichtigen Open-Access-Zeitschriften.
* Die Daten sollen mittels [csv](http://de.wikipedia.org/wiki/CSV_(Dateiformat)) in einem maschinenlesbaren, plattformübergreifenden Format zur Verfügung gestellt werden.
* Es ist sichergestellt, dass die Daten unter einer [Open-Data-Commons](http://opendatacommons.org/)-Lizenz öffentlich verfügbar und nachnutzbar sind.
* Eine Ansprechpartnerin oder ein Ansprechpartner an der beisteuernden Einrichtung ist benannt.

## Datensatz

Der Datensatz baut auf bereits etablierte Melderoutinen an den einzelnen Einrichtungen im Rahmen der Publikationsfonds auf. Dies gilt insbesondere für Universitäten, die zusätzliche Förderungen durch die DFG im Rahmen des Programms [Open Access Publizieren](http://www.dfg.de/foerderung/programme/infrastruktur/lis/lis_foerderangebote/open_access_publizieren/) erhalten.

Der Datensatz wird aus den verteilten Tabellen der beitragenden Einrichtungen zusammengestellt. Um die Ausgaben vergleichbar zu machen, werden die Verlags- und Zeitschriftentitelansetzungen mittels automatischer Anreicherungsverfahren durchgeführt (CrossRef). Durch weitere Anreicherung der Nachweise mit Informationen z.B. aus dem disziplinären Repository [Europe PubMed Central](http://europepmc.org/) oder dem [DOAJ](https://doaj.org) werden weitere Felder automatisch ausgefüllt.

OpenAPC  erfasst  aus  Gründen  der  Einheitlichkeit  ausschließlich  APC-Gebühren, die für Zeitschriftenartikel entrichtet wurden. Andere Publikationstypen wie Konferenzbeiträge oder Buchkapitel werden nicht aufgenommen.

Im Sinne der Sichtbarkeit und Nachnutzung wird der Datensatz über [GitHub](https://github.com/) verfügbar gemacht.

## Datenschema

Jede Variable (Pflichtfelder und optionale Felder) bildet eine Spalte, und pro Artikel wird eine Zeile verwendet.

Eine Übersicht des Open-APC-Datenschemas ist [[hier|schema]] zu finden. [Dieser Beitrag](https://github.com/OpenAPC/openapc-de/blob/2.11.0/data/unileipzig/Transparenz2015_UL.csv) der Universität Leipzig ist ein gutes Beispiel für eine Schema-konforme Einreichung.

### Pflichtfelder

Folgende Variablen sind obligatorisch:

`institution` &mdash; Name der Universität oder außeruniversitären Forschungseinrichtung

`period` &mdash; Jahr der Rechnungsbezahlung

`euro`  &mdash; Rechnungsbetrag, der den Haushalt der bezahlenden Einrichtung belastet.

`doi`  &mdash; Digital Object Identifier 

`is_hybrid`  &mdash; Wurde der Artikel in einer subskriptionspflichtigen Zeitschrift veröffentlicht? Angabe FALSE oder TRUE.

### Optionale Felder

Bei Veröffentlichungen, die über keine **keine DOI** verfügen, sind die folgenden optionalen Felder ebenfalls anzugeben. 

`publisher` &mdash; Verlag

`journal_full_title` &mdash; Titel der Zeitschrift

`issn` &mdash; International Standard Serial Numbers

`url` &mdash; URL zum Artikel

## Zusammensetzung der gemeldeten Kosten

Um Vergleichbarkeit zu gewährleisten, sollte sich der im Feld `euro` gemeldete Betrag gemäß folgender Regeln zusammensetzen:
* Alle gemeldeten APC-Kosten sind grundsätzlich als Bruttowerte aufzufassen, modifizierende Faktoren wie Steuern oder Rabatte sollten in den Betrag inkludiert sein (Oder anders ausgedrückt: Es ist der APC-Betrag maßgeblich, der letztlich den Haushalt einer Institution belastet hat). Diese Einflüsse werden im Datensatz nicht gesondert erfasst, können aber in der Selbstdarstellung der Institution in Form einer README als Teil der Datenbereitstellung näher erläutert werden ([Beispiel](https://github.com/OpenAPC/openapc-de/blob/master/data/mpg/README.md)).
* Zu diesem Prinzip gibt es eine Ausnahme: Falls die Kosten für einen Artikel zwischem mehreren Institutionen aufgeteilt wurden (Splitting), sollte lediglich eine der Einrichtungen den Gesamtbetrag an OpenAPC melden. 
* Das Bruttoprinzip bezieht sich auschließlich auf die APC-Kosten selbst. Zusätzliche Kostenpunkte wie _submission fees_ oder _page/colour charges_ sollten nicht im gemeldeten Betrag enthalten sein.
* Einige Zeitschriften erheben zusätzliche Gebühren, wenn nachträglich Korrekturen (Corrigenda) für publizierte Artikel veröffentlicht werden. Auch solche Beträge sind nicht Bestandteil einer APC im eigentlichen Sinne und sollten daher weder auf die APC-Kosten aufgeschlagen noch als eigenständige Einheit (falls eine separate DOI vergeben wurde) an OpenAPC gemeldet werden.
* Es werden nur solche Artikel aufgenommen, die dem "klassischen" APC-Modell entsprechen, d.h. OA-Publikation gegen direkte Zahlung eines Geldbetrags. Artikel aus alternativen Abrechnungsmodellen (z.B. RSC Vouchers/Offsetting-Verträge), bei denen ein Kostenbetrag lediglich a posteriori kalkuliert wurde, sollten keine Berücksichtigung finden.
* Es sollten nur Artikel mit einem positiven APC-Betrag gemeldet werden, also keine "Freiartikel" mit einem Betrag von 0€, die beispielsweise im Rahmen von Rabatten, für Reviewtätigkeiten oder als Kompensation gewährt werden.

## Einreichung

Ihre CSV-Dateien können sie dem OpenAPC-Projekt auf 2 Arten zur Verfügung stellen:

1. Per Mail an `openapc at uni-bielefeld.de`
2. Per Pull Request direkt auf GitHub. Dieser Vorgang wird im Folgenden genauer erläutert. 

### GitHub-Workflow: Hinzufügen einer neuen Institution

Um Daten erstmalig für eine Institution hinzuzufügen, sind die folgenden Schritte nötig:

1. [Registrierung](https://github.com/join) auf GitHub (kostenfrei) - der Nutzername sei im Folgenden als `YOURUsername` bezeichnet
2. Einen [Fork](https://help.github.com/articles/fork-a-repo) des Original-OpenAPC-Repositorys unter ihrem Benutzerkonto erstellen
3. Lokale Kopie (clone) des Forks auf ihrem Rechner anlegen
4. Neuen Ordner für die Institution im Verzeichnis `data` anlegen
5. Dateien in diesem Ordner ablegen
6. Kopie des lokal veränderten Repository auf GitHub veröffentlichen
7. per Pull Request die Aufnahme in die Datensammlung der Open APC Initiative beantragen

Nach der Registrierung und dem Fork führen sie die Schritte 3-6 auf ihrem lokalen Rechner folgendermaßen durch:

Erstellen einer lokale Kopie:

```
$ git clone https://github.com/YOURUsername/openapc-de.git
```

Neuen Ordner für ihre Institution hinzufügen:

```
$ cd openapc-de/data
$ mkdir YOURfolder
```
Die `csv`-Tabelle(n) in den Ordner `YOURfolder` kopieren:

```
$ cp YOURdata.csv openapc-de/data/YOURfolder
```

Add/Commit durchführen und in GitHub hochladen:

```
$ git add openapc-de/data/YOURfolder/
$ git commit -m "APC fees paid at my Institution from 2012 until 2014"
$ git push origin master
```

Um die Dateien im letzten Schritt 7 in das OpenAPC-Ausgangsrepository hinzuzufügen, muss ein [Pull Request](https://help.github.com/articles/using-pull-requests) gestellt werden.


### GitHub-Workflow: Aktualisieren Ihrer Daten

Um bereits existierende Daten einer Institution zu aktualisieren bzw. zu ergänzen, sind die folgenden Schritte nötig:

1. Lokales Repository auf den aktuellen Stand des Open-APC-Repository bringen (Details dazu [hier](https://help.github.com/articles/fork-a-repo/#keep-your-fork-synced))
2. Daten im Ordner der eigenen Institution verändern
4. Kopie des lokal veränderten Repository auf GitHub veröffentlichen
5. per Pull Request die Aufnahme in die Datensammlung der Open APC Initiative beantragen


## Anreicherung

Nach dem Pull Request (bzw. der Einreichung per Mail) werden die Daten vom OpenAPC-Projekt zunächst normalisiert und angereichert. Üblicherweise wird dazu zu jeder hochgeladenen CSV-Datei eine angereicherte Variante in ihrem Verzeichnis abgelegt, gekennzeichnet durch das Suffix `_enriched` im Dateinamen. Nach der Anreicherung werden die Daten in den OpenAPC-Datensatz aufgenommen, der anschließend eine neue Versionsnummer erhält.

Die Anreicherungsschritte umfassen:

- Verlags- und Zeitschriftentitelansetzung, Hinzufügen von ISSN- und Lizenzinformationen (CrossRef)
- Bestimmung von PMID und PMCID (Europe PubMed Central)
- Abgleich mit dem Web of Science und Speicherung der Datenbankidentnummer `ut`
- Abfrage, ob die Zeitschrift im DOAJ verzeichnet ist
- Hinzufügen einer möglichen Linking-ISSN 

## Lizenz

Derzeit findet folgende Lizenz Anwendung:

> Datasets are made available under the Open Database License: http://opendatacommons.org/licenses/odbl/1.0/. Any rights in individual contents of the database are licensed under the Database Contents License: http://opendatacommons.org/licenses/dbcl/1.0/

## Contributor

Alle Beiträgerinnen und Beiträger werden [namentlich](https://github.com/OpenAPC/openapc-de#contributors) genannt.

## Nachnutzung

Neben der dynamisch aktualisierten Startseite des [GitHub-Repositorys](https://github.com/OpenAPC/openapc-de) (basierend auf [R Markdown](https://github.com/OpenAPC/openapc-de/blob/master/README.Rmd)) betreibt OpenAPC außerdem einen [OLAP-Server](http://olap.intact-project.org) zur zielgerichteten Datenabfrage sowie darauf aufbauend eine Website mit [Treemap-Visualisierungen](http://treemaps.intact-project.org/) der gesammelten APC-Daten.  

Mögliche weitere Anwendungsfälle:

- Standardisierte Reportingskripte mittels R
- Sichtbarmachung mittels des [Europe PMC External Link Service](http://blog.europepmc.org/2013/07/new-europe-pmc-external-links-service.html)
