
## Minimal requirements

* The data contains an academic institution's expenditures on a per-article basis for publishing in fee-based Open Access journals
* The data should be made available in a machine-readable, platform independent format ([CSV](https://en.wikipedia.org/wiki/Comma-separated_values)).
* The data is provided under an [Open Data Commons](http://opendatacommons.org/) license to ensure public access and reusability.
* A contact person is designated at the contributing institution.

## Data set

The data set is composed of the contributing institutions's distributed tables. Journal titles and publisher names are imported from CrossRef via automated enrichment routines to make expenditures comparable. Additional metadata is collected from services like [Europe PubMed Central](http://europepmc.org/) or the [DOAJ](https://doaj.org).

The data set is made available on [GitHub](https://github.com/).

## Data schema

Every schema field is represented by a table column and every article conforms to a single table row. 

The OpenAPC data schema is described [[here|schema]]. [This contribution](https://github.com/OpenAPC/openapc-de/blob/2.11.0/data/unileipzig/Transparenz2015_UL.csv) from Leipzig University is an example of a table which conforms to the schema.

### Mandatory fields

These variables must be present in every contribution:

`institution` &mdash; Top-level organisation which covered the fee

`period` &mdash; Year of APC payment

`euro`  &mdash; The final amount that was paid in Euro, including VAT and all additional fees. The OpenAPC dataset does not explicitly track special reasons which might influence prices, like prepayment discounts, central billing agreements or individual waivers. However, institutions are encouraged to give details on such circumstances in a README file which can be added to their individual data folders (see below).

`doi`  &mdash; Digital Object Identifier 

`is_hybrid`  &mdash; Should be TRUE if the article was published in a subscription-based Journal ('hybrid journal'), FALSE if the journal was fully Open Access.

### Optional fields

If the article does **not have a DOI assigned**, these 4 fields have to be given as well:

`publisher` &mdash; The publisher

`journal_full_title` &mdash; Title of the journal

`issn` &mdash; International Standard Serial Number

`url` &mdash; A URL linking to the article full text 

## Submission

There are two ways to provide OpenAPC with your data:

1. Sending a mail to `openapc at uni-bielefeld.de`
2. Initiating a _pull request_ on GitHub. This process works as follows:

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