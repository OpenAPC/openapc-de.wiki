
## Minimal requirements

* The data contains an academic institution's expenditures on a per-article basis for publishing in fee-based Open Access journals
* The data should be made available in a machine-readable, platform independent format ([CSV](https://en.wikipedia.org/wiki/Comma-separated_values)).
* The data is provided under an [Open Data Commons](http://opendatacommons.org/) license to ensure public access and reusability.
* A contact person is designated at the contributing institution.

## Data set

The complete OpenAPC data set is composed of all the contributing institutions's distributed tables. Journal titles and publisher names are imported from CrossRef via automated enrichment routines to make expenditures comparable. Additional metadata is collected from services like [Europe PubMed Central](http://europepmc.org/) or the [DOAJ](https://doaj.org).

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

1. By sending a mail to `openapc at uni-bielefeld.de`
2. By initiating a _pull request_ on GitHub. This process works as follows:

### GitHub workflow: Adding a new institution

The following steps are required if an institution wants to add data for the first time:

1. [Register](https://github.com/join) a user account on GitHub (if you don't have one already)
2. Create a [fork](https://help.github.com/articles/fork-a-repo) of the original OpenAPC repository
3. Clone the fork on your local machine
4. Create a new folder for your institution in the `data` directory
5. Copy the data you want to add (tables, README) into the folder
6. Push your changes back to GitHub
7. Create a pull request and wait for the OpenAPC maintainer to accept it.

Steps 3 &mdash; 6 can be executed on your machine as follows (requires a command line environment and a git client):

Create local clone:

```
$ git clone https://github.com/YOURUsername/openapc-de.git
```

Add a new instituional folder:

```
$ cd openapc-de/data
$ mkdir YOURfolder
```
Add your `csv`-table(s) and an optional README file to the folder:

```
$ cp YOURdata.csv openapc-de/data
```

Add/commit the data and push it back to GitHub:

```
$ git add openapc-de/data/YOURfolder/
$ git commit -m "APC fees paid at my Institution from 2012 until 2014"
$ git push origin master
```

Finally create a [pull request](https://help.github.com/articles/using-pull-requests) to make it possible for OpenAPC to include your new data.

### GitHub workflow: Updating your data

The following steps are required to add or update data:

1. Sync your fork and your local repository to mirror the current state of the OpenAPC repository ([details](https://help.github.com/articles/fork-a-repo/#keep-your-fork-synced))
2. Make changes to the content of your institutional data folder
3. Add, commit and push your changes back to GitHub
5. Create a pull request and wait for the OpenAPC maintainer to accept it.


## Enrichment

After receiving your files (Either by pull request or by mail), OpenAPC will normalise your data and enrich it. For every contributed data file an enriched version will be created and added to your data folder, usually marked by adding an `_enriched` suffix to the file name. The enriched data will then be integrated into the OpenAPC core data set, increasing its revision number. 

The enrichment process consists of the following steps:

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