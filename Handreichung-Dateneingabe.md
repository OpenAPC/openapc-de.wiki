## Ziel 

Das Ziel des Vorhabens ist es, 

- einen einrichtungsübergreifenden Datensatz über die Ausgaben der deutschen Wissenschaftseinrichtungen für Veröffentlichungen in reinen Open-Access-Zeitschriften unter verbindlichen Lizenzbedingungen zu veröffentlichen,

- die Berichterstattung der Kosten transparent und nachvollziehbar zu gestalten,

- eine Community-of-Practice für den Umgang mit Publikationskosten an wissenschaftlichen Informationsinfrastrukturen zu bilden.

## Mindestanforderung

- Die Daten beinhalten die Ausgaben je Artikel einer akademischen Einrichtung für die Veröffentlichung in kostenpflichtigen Open-Access-Zeitschriften.

- Die Daten sollen mittels [csv](http://de.wikipedia.org/wiki/CSV_(Dateiformat)) in einem maschinenlesbaren, plattformübergreifenden Format zur Verfügung gestellt werden.

- Es ist sichergestellt, dass die Daten unter einer [Open-Data-Commons](http://opendatacommons.org/)-Lizenz öffentlich verfügbar und nachnutzbar sind.

- Eine Ansprechpartnerin, ein Ansprechpartner an der beisteuernden Einrichtung ist benannt.

## Datensatz

Der Datensatz baut auf bereits etablierte Melderoutinen an den einzelnen Einrichtungen im Rahmen der Publikationsfonds auf. Dies gilt insbesondere für Universitäten, die zusätzliche Förderungen durch die DFG im Rahmen des Programms [Open Access Publizieren](http://www.dfg.de/foerderung/programme/infrastruktur/lis/lis_foerderangebote/open_access_publizieren/) erhalten.

Der Datensatz besteht aus verteilten Tabellen der beitragenden Einrichtungen. Um die Ausgaben vergleichbar zu machen, werden die Verlags- und Zeitschriftentitelansetzungen mittels automatischer Anreicherungsverfahren in einer Tabelle disambiguiert. Durch die Anreicherung der Nachweise mit Informationen z.B. aus dem disziplinären Repository [Europe PubMed Central](http://europepmc.org/) sollen weitere Variablen wie Datum der Einreichung, Volltextversionen oder Lizenz sukzessive ergänzt werden.

## Datenfelder

Jede Variable (Pflichtfelder und optionale Felder) bildet eine Spalte und pro Artikel wird eine Zeile verwendet.

Wenn ein Wert nicht verfügbar ist, bitte dies mit `NA` kenntlich machen.

### Pflichtfelder

Folgende Variablen sind obligatorisch:

`Institution` &mdash; Name der Universität oder außeruniversitären Forschungseinrichtung

`Period` &mdash; Jahr der Rechnungsbezahlung

`EURO`  &mdash; Rechnungsbetrag inklusive Rabatte und Steuern, die den Hauhalt der bezahlenden Einrichtung belastet. Besondere Vereinbarungen mit Verlagen, etwa Vorauszahlmodelle mit Rabatten, werden im Datensatz nicht gesondert erfasst. Diese können aber in der Selbstdarstellung des Publikationsfonds in Form einer README als Teil der Datenbereitstellung erläutert werden

`DOI`  &mdash; Digital Object Identifier. 

### Optionale Felder

Bei Veröffentlichungen, die über keine in CrossRef-registrierte DOI verfügen, sind die optionalen Felder ebenfalls anzugeben. 

`Publisher` &mdash; Verlag

`Journal` &mdash; Zeitschrift

`ISSN.1`  &mdash; ISSN

`ISSN.2` &mdash; ISSN alternative / elektronische Ausgabe

Wenn zusätzlich ein Nachweis in einem offen zugänglichen Nachweissystem, z.B Repository, CRIS oder Hochschulbibliographie, besteht:

`base.url` &mdash; Homepage des Services

`record.id` &mdash; Identnummer des Eintrags

### Veröffentlichung

Im Sinne der Sichtbarkeit und Nachnutzung wird der Datensatz über [GitHub](https://github.com/) verfügbar gemacht. Die [Registrierung](https://github.com/join) ist kostenfrei. 

> **Abkürzung: Schicke die Tabelle an najko.jahn at uni-bielefeld.de**

Fork Ausgangsrepository: ([Einführung Fork](https://help.github.com/articles/fork-a-repo))

Erstelle eine lokale Kopie:

```
$ git clone https://github.com/YOURUsername/unibiAPC.git
```

Füge die APC Tabelle hinzu:

```
$ cd unibiAPC/data
$ mkdir YOURfolder
```

Kopiere die `csv`-Tabelle in den Ordner `YOURfolder` und lade sie in GitHub hoch.

```
$ git add unibiAPC/data/YOURfolder/
$ git commit -m "APC fees paid at my Uni from 2012 until 2014"
$ git push origin master
```

Überführe die Dateien in das Ausgangsrepository

Um die Dateien in das Ausgangsrepository hinzuzufügen, nutze die [Pull Request](https://help.github.com/articles/using-pull-requests) Funktionalität.

### Anreicherung

Nach dem Pull Request werden die Daten in das Ausgangsrepository aufgenommen. Durch [DOI Content Negotiation](http://crosscite.org/cn/) werden Verlags- und Zeitschriftentitelansetzung normalisiert und die ISSNs hinzugefügt. Wenn kein Nachweis in CrossRef besteht, gilt die Ausgangsbezeichnung.

Weitere Anreicherungsschritte umfassen:

- PMID und PMCID mittels Europe PubMed Central Anfrage
- Abgleich mit dem Web of Science und Speicherung der Datenbankidentnummer `UT`

### Lizenz

Derzeit findet folgende Lizenz Anwendung:

> Datasets are made available under the Open Database License: http://opendatacommons.org/licenses/odbl/1.0/. Any rights in individual contents of the database are licensed under the Database Contents License: http://opendatacommons.org/licenses/dbcl/1.0/

### [Contributor] (https://github.com/OpenAPC/openapc-de#contributors)

Alle Beiträgerinnen und Beiträger werden namentlich genannt.

### Nachnutzung

Anwendungsbeispiele wie [Visualisierungen](http://njahn82.github.io/unibiAPC/#unide) oder Beispielauswertungen sollen die Nachnutzung motivieren. 
Mögliche weitere Kandidaten:

- Standardisierte Reportingskripte mittels R
- Sichtbarmachung mittels des [Europe PMC External Link Service](http://blog.europepmc.org/2013/07/new-europe-pmc-external-links-service.html)

## Verwandte Initiativen


### Wellcome Trust

Der [Wellcome Trust hat im März 2014](http://blog.wellcome.ac.uk/2014/03/28/the-cost-of-open-access-publishing-a-progress-report/) einen Datensatz über seine finanzierten Artikel offengelegt. Mittels Auslagerung der Datenbereinigungsschritte an Dritte („Crowdsourcing“) gelang es innerhalb weniger Wochen, eine belastbare Basis über die Kosten je Artikel zu schaffen. Besonders beachtenswert ist die Verwendung von Publikations- und Repositorien-Identifier (DOI bzw PubMed Central ID), damit Nachweis, Zugang und Nachnutzung der finanzierten Artikel sichergestellt ist. Dieser Ansatz soll zugleich der Disambiguierung der bibliographischen Angaben dienen.

Tabelle:
https://docs.google.com/spreadsheets/d/1RXMhqzOZDqygWzyE4HXi9DnJnxjdp0NOhlHcB5SrSZo

### JISC Collections

Im Rahmen des Vorhabens "Total Cost of Ownership" haben folgende britische Universitäten detaillierte Informationen auf Artikelebene bereitgestellt:

- [University of Warwick](http://dx.doi.org/10.6084/m9.figshare.1063704), 
- [University of Sussex](http://dx.doi.org/10.6084/m9.figshare.1066953), 
- [University of Liverpool](http://dx.doi.org/10.6084/m9.figshare.1083499),
- [Imperial](http://dx.doi.org/10.6084/m9.figshare.1086122),
- [University of Cambridge](http://dx.doi.org/10.6084/m9.figshare.987118),
- [Queen's University Belfast](http://dx.doi.org/10.6084/m9.figshare.997733),
- [University of Portsmouth](http://dx.doi.org/10.6084/m9.figshare.1297137).

https://www.jisc-collections.ac.uk/News/Releasing-open-data-about-Total-Cost-of-Ownership/

Weitere britische Daten mit Visualisierungen: http://apc.ooz.cottagelabs.com/ ([Erläuterungen](http://jiscmonitor.jiscinvolve.org/wp/2014/11/11/apc-aggregation-data-model-and-analytical-usage-by-richard-jones/))