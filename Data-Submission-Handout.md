
## Minimal requirements

* The data contains an academic institution's expenditures on a per-article basis for publishing in fee-based Open Access journals
* The data should be made available in a machine-readable, platform independent format ([CSV](https://en.wikipedia.org/wiki/Comma-separated_values)).
* The data is provided under an [Open-Data-Commons](http://opendatacommons.org/) license to ensure public access and reusability.
* A contact person is designated at the contributing institution.

## Data set

The data set is composed of the contributing institutions's distributed tables. Journal titles and publisher names are imported from CrossRef via automated enrichment routines to make expenditures comparable. Additional metadata is collected from services like [Europe PubMed Central](http://europepmc.org/) or the [DOAJ](https://doaj.org).

The data set is made available on [GitHub](https://github.com/).

## Datenschema

Jede Variable (Pflichtfelder und optionale Felder) bildet eine Spalte, und pro Artikel wird eine Zeile verwendet.

Eine Übersicht des Open-APC-Datenschemas ist [[hier|schema]] zu finden. [Dieser Beitrag](https://github.com/OpenAPC/openapc-de/blob/2.11.0/data/unileipzig/Transparenz2015_UL.csv) der Universität Leipzig ist ein gutes Beispiel für eine Schema-konforme Einreichung.

### Pflichtfelder

Folgende Variablen sind obligatorisch:

`institution` &mdash; Name der Universität oder außeruniversitären Forschungseinrichtung

`period` &mdash; Jahr der Rechnungsbezahlung

`euro`  &mdash; Rechnungsbetrag inklusive Rabatte und Steuern, die den Hauhalt der bezahlenden Einrichtung belastet. Besondere Vereinbarungen mit Verlagen, etwa Vorauszahlmodelle mit Rabatten, werden im Datensatz nicht gesondert erfasst. Diese können aber in der Selbstdarstellung des Publikationsfonds in Form einer README als Teil der Datenbereitstellung erläutert werden

`doi`  &mdash; Digital Object Identifier 

`is_hybrid`  &mdash; Wurde der Artikel in einer subskriptionspflichtigen Zeitschrift veröffentlicht? Angabe FALSE oder TRUE.

### Optionale Felder

Bei Veröffentlichungen, die über keine **keine DOI** verfügen, sind die folgenden optionalen Felder ebenfalls anzugeben. 

`publisher` &mdash; Verlag

`journal_full_title` &mdash; Titel der Zeitschrift

`issn` &mdash; International Standard Serial Numbers

`url` &mdash; URL zum Artikel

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
$ cp YOURdata.csv openapc-de/data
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
- Hinzufügen einer möglich Linking-ISSN 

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