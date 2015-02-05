## Projektwiki Offenlegung von Publikationsgebühren für Open Access Zeitschriften

### [Überblick (README)](https://github.com/njahn82/unibiAPC/blob/master/README.md)

Die Readme ist als dynamisches `RMarkdown` Dokument verfasst. In der [README.Rmd](https://github.com/njahn82/unibiAPC/blob/master/README.Rmd) findet sich also auch der Quellcode für die Erstellung der Abbildungen anhand des Datensatzes. Um Abbildungen in `R` zu aktualisieren:

```{r}
require(knitr)
require(ggplot2)

knit("README.Rmd")
```

### Dokumentationen

[Handreichung Dateneingabe](https://github.com/njahn82/unibiAPC/wiki/Handreichung-Dateneingabe)

### Protokolle 

[Protokoll 19. August 2014](https://github.com/njahn82/unibiAPC/wiki/Protokoll-Kick-Off-19.-August)

### Dissemination
(bitte ergänzen)

* [Ankündigungen](https://github.com/njahn82/unibiAPC/wiki/Ank%C3%BCndigungen)

## Stand der Aktivitäten

### Umfang

Der Datensatz dokumentiert derzeit 1599 Open-Access-Artikel, deren Veröffentlichung zehn Universitäten und außeruniversitäre Forschungseinrichtungen in Deutschland im Umfang von rund 1.938.505 EURO finanziert haben. 


|                 | Articles| Fees paid in EURO| Mean Fee paid|
|:----------------|--------:|-----------------:|-------------:|
|MPG              |      710|         885731.68|       1247.51|
|KIT              |      194|         228626.36|       1178.49|
|Regensburg U     |      163|         182609.56|       1120.30|
|Bielefeld U      |      159|         186096.22|       1170.42|
|Duisburg-Essen U |      106|         120575.00|       1137.50|
|Konstanz U       |       85|         107776.13|       1267.95|
|FZJ - ZB         |       76|          90410.94|       1189.62|
|Leipzig U        |       60|          79602.89|       1326.71|
|Hannover U       |       42|          53305.10|       1269.17|
|TU Clausthal     |        4|           3770.77|        942.69|

Tabelle 1: Teilnehmende Universitäten und außeruniversitäre Forschungseinrichtungen

Die geförderten Artikel entfallen auf 55 verschiedene Verlage und 299 Zeitschriftentitel. 


|                                  | Articles| Fees paid in EURO| Mean Fee paid|
|:---------------------------------|--------:|-----------------:|-------------:|
|Springer Science + Business Media |      688|         851217.25|       1237.23|
|Public Library of Science (PLoS)  |      385|         492265.16|       1278.61|
|Frontiers Media SA                |      114|         142659.31|       1251.40|
|IOP Publishing                    |       78|          82758.78|       1061.01|
|Copernicus GmbH                   |       72|          86711.64|       1204.33|
|Optical Society of America (OSA)  |       58|          88026.52|       1517.70|
|Hindawi Publishing Corporation    |       34|          24890.82|        732.08|
|MDPI AG                           |       27|          26425.74|        978.73|
|Wiley-Blackwell                   |       20|          27610.80|       1380.54|
|Oxford University Press (OUP)     |       12|          20033.11|       1669.43|
|other (n=45)                      |      111|          95905.52|        864.01|

Tabelle 2: Publikationsgebühren je Verlag


|                            | Articles| Fees paid in EURO| Mean Fee paid|
|:---------------------------|--------:|-----------------:|-------------:|
|PLoS ONE                    |      331|         385460.94|       1164.53|
|New J. Phys.                |       78|          82758.78|       1061.01|
|BMC Genomics                |       77|          97569.90|       1267.14|
|BMC Bioinformatics          |       64|          78769.42|       1230.77|
|Opt. Express                |       55|          85037.92|       1546.14|
|BMC Evol Biol               |       45|          56682.46|       1259.61|
|Front. Psychology           |       38|          48408.16|       1273.90|
|Atmos. Chem. Phys. Discuss. |       30|          39135.23|       1304.51|
|BMC Plant Biology           |       29|          38171.94|       1316.27|
|Genome Biol                 |       24|          41316.76|       1721.53|
|other (n=289)               |      828|         985193.14|       1189.85|

Tabelle 3: Publikationsgebühren je Zeitschriftentitel

Abbildung 1 weist die Lage- und Streumaße der bezahlten Publikationsgebühr je beteiligter Einrichtung nach.




![Abbildung 1: Publikationsgebühr je Einrichtung](figure/boxplot_institution.png)

### Meldeprozess

Die Meldung der Publikationskosten erfolgt über die Social Coding Plattform GitHub. Textbasierte `csv`-Tabellen und die GIT-Versionskontrolle stellen sicher, dass jede Ergänzung gespeichert und, bei Bedarf, wiederhergestellt werden kann.

Eine [Handreichung](https://github.com/njahn82/unibiAPC/wiki/Handreichung-Dateneingabe) beschreibt die einzelnen Schritte. Der Datensatz baut auf bereits etablierte Melderoutinen an den einzelnen Einrichtungen im Rahmen der Publikationsfonds auf. Dies gilt insbesondere für Universitäten, die zusätzliche Förderungen durch die DFG im Rahmen des Programms [Open Access Publizieren](http://www.dfg.de/foerderung/programme/infrastruktur/lis/lis_foerderangebote/open_access_publizieren/) erhalten. 

Wenn meldende Einrichtungen nicht GitHub verwenden möchte, können die Tabellen auch per Email gesendet werden; die UB Bielefeld übernimmt dann die Datenveröffentlichung.

### Anreicherung

Damit die verteilten Publikationskosten der Einrichtungen vergleichbar sind, findet eine Normalisierung der Metadaten über automatische API-Abfragen mittels der `doi` statt. 

|Quelle  		|Variable  |Beschreibung 	   								|
|:--------------|:---------|:-----------------------------------------------|
|CrossRef		|Publisher 				|Verlag             				|
|CrossRef		|Journal   				|Zeitschriftentitel 				|
|CrossRef		|ISSN.1    				|ISSN 			   					|
|CrossRef		|ISSN.2    				|alternative ISSN   				|
|CrossRef		|indexed_in_CrossRef	|Artikel in CrossRef? (logical)		|	
|EuropePMC		|PMID      				|PubMed ID          				|
|EuropePMC  	|PMCID     				|PubMed Central ID  				|
|Web of Science	|ut        				|Web of Science ID   		    	|
|DOAJ           |DOAJ      				|Zeitschrift im DOAJ? (logical)		|

Rund 98% der gemeldeten Artikel sind auch in CrossRef indexiert. Sollte ein Artikel nicoht durch CorssRef indexiert sein, werden die Ansetzungen der meldenden Einrichtung übernommen. Fehlende Informationen sind mit `NA` gekennzeichnet.

Die Anreicherungen erfolgen skriptbasiert und nutzen Module der Open-Source-Communities [rOpenSci](http://ropensci.org/) und [LibreCat](http://librecat.org/) nach.


### Auswertungen

Die Organisation des Datensatzes folgt der Idee der [**Tidy Data**](http://vita.had.co.nz/papers/tidy-data.pdf). Dadurch soll sichergestellt werden, dass Datenanalysen über offenen statistische Umgebungen wie [R](http://www.r-project.org/) aus dem Datensatz heraus gelingen.

Erste Auswertungsmöglichkeiten befinden sich in der [README](https://github.com/njahn82/unibiAPC). Die Visualisierungen auf der [Projektwebseite](http://njahn82.github.io/unibiAPC/) sollen öffentlichkeitswirksam die Mittelflüsse abbilden. Sie basieren auf [d3.js](http://d3js.org/).

### Zitierung und Archivierung

Die GitLab-Plattform der Universitätsbibliothek Bielefeld speichert ein [Remote Repository](https://gitlab.ub.uni-bielefeld.de/njahn/unibiapc) einschließlich der Versionsgeschichte. Das Remote Repository ist bei DataCite unter [doi:10.4119/UNIBI/UB.2014.18](http://doi.org/10.4119/UNIBI/UB.2014.18) registriert.

### Verwandte Initiativen

Insbesondere JISC und der Wellcome Trust sind international sichtbare Treiber für die transparente Zugänglichmachung von Open-Access-Publikationskosten: Über FigShare sind


## Vorgehen Aktualisierung Preisinformation für das Jahr 2014




### Entwicklungsziele

- Internationalisierung der Projektdarstellung und Dokumentationen im Wiki
- Konsolidierung und bessere Dokumentation der Datenbereinigung und -anreicherung
- Standardisierte Reports für die Unterstützung des Berichtswesens der Einrichtungen
- Automatisierte und webbasierte Abbildungen mittels d3.js (oder alternative Bibliotheken)
- Unterstützung von emergenten Standards für die Bereitstellung der APC-Infos

Für die gemeinsame Bearbeitung wäre sicherlich ein **Hackathon** im Umfang von 2 Tagen im April/Mai hilfreich.

### Dissemination

- Proposal ELAG, LIBER
- Poster Bibliothekartag
- Open-Access-Tage

