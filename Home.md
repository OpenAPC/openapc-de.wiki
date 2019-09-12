## Projektwiki Offenlegung von Publikationskosten (APC) in Open-Access-Zeitschriften


### Ziel 

Das Ziel des Vorhabens ist es, 

* einen einrichtungsübergreifenden Datensatz über die Ausgaben der deutschen Wissenschaftseinrichtungen für Veröffentlichungen in reinen Open-Access-Zeitschriften unter verbindlichen Lizenzbedingungen zu veröffentlichen,
* die Berichterstattung der Kosten transparent und nachvollziehbar zu gestalten,
* eine Community-of-Practice für den Umgang mit Publikationskosten an wissenschaftlichen Informationsinfrastrukturen zu bilden.

### Überblick: README

Die [README](../blob/master/README.md) ist als dynamisches `RMarkdown` Dokument verfasst. In der [README.Rmd](../blob/master/README.Rmd) findet sich also auch der Quellcode für die Erstellung der Abbildungen anhand des Datensatzes. Um Abbildungen in `R` zu aktualisieren:

```{r}
require(knitr)
require(ggplot2)

knit("README.Rmd")
```

### Dissemination

Ergänzungen bitte an openapc@uni-bielefeld.de

#### Beiträge über das Vorhaben

* Pieper, Dirk. (2019, June). The Impact of Springer Compact Agreements on OA Transformation from a Data Analysis Perspective. Zenodo. <http://doi.org/10.5281/zenodo.3259869>
* Pieper D, Broschinski C. OpenAPC: a contribution to a transparent and reproducible monitoring of fee-based open access publishing across institutions and nations. Insights the UKSG journal. 2018;31. <https://doi.org/10.1629/uksg.439>
* Jahn N, Tullney M. A study of institutional spending on open access publication fees in Germany. *PeerJ*. 2016;4: e2323. <https://doi.org/10.7717/peerj.2323>
* Jahn N, Tullney M. Neue Marktkonzentration? Eine Analyse der Open-Access-Kosten in Deutschland. *Forschung & Lehre*. 2016;23(10):886-887.<http://www.forschung-und-lehre.de/wordpress/?p=22067>
* [Marco Tullney: Transparenz für Kosten von Open-Access-Publikationen, TIBBlog, 27.08.2014](http://blogs.tib.eu/wp/tib/2014/08/27/transparenz-fuer-kosten-von-open-access-publikationen/)
* [Marco Tullney: Zahlungen für Open-Access-Artikel aus dem Publikationsfonds veröffentlicht, TIBBlog, 15.09.2014
](http://blogs.tib.eu/wp/tib/2014/09/15/zahlungen-fuer-open-access-artikel-aus-dem-publikationsfonds-veroeffentlicht/)
* [Heinz Pampel: Offenlegung von Open-Access-Publikationsgebühren in Deutschland, wisspub, 7.11.2014](http://wisspub.net/2014/11/07/offenlegung-von-open-access-publikationsgebuhren-in-deutschland/)
* [Ulrich Herb: Die Kosten des wissenschaftlichen Publizierens, telepolis, 20.11.2014](http://www.heise.de/tp/artikel/43/43350/1.html)

#### Vorträge mit Bezug zum Vorhaben

* [Dirk Pieper: Collecting data on fee-based Open Access publishing. Tromsø, 10th Munin Conference, 01.12.2015](http://site.uit.no/muninconf/?page_id=519)
* [Marco Tullney: OpenAPC. Open-Access-Publikationskosten als Open Data. Zürich, Open-Access-Tage 2015, 08.09.2015](http://doi.org/10.5281/zenodo.30657)
* [Adriana Sikora: APC-Handling: MPDL-Werkstattbericht und Perspektiven. Zürich, Open-Access-Tage 2015, 08.09.2015](https://open-access.net/community/open-access-tage/open-access-tage-2015-zuerich/programm/)
* [Heinz Pampel: Open-Access-Publikationsfonds – strategisches Instrument der Informationsinfrastruktur. Jülich – Helmholtz Open Science Workshop 2014. Jülich, 30.09.2014] (http://de.slideshare.net/heinzpampel/openaccesspublikationsfonds-strategisches-instrument-der-informationsinfrastruktur)
* [Dirk Pieper: OpenAPC, Open Science Days 2014, 14.10.2014] (http://pubman.mpdl.mpg.de/pubman/item/escidoc:2062425/component/escidoc:2062471/open_apc.pdf)
* [Dirk Pieper: Perspective of a Customer: Handling APCs at an Academic Institution, APE, 20.01.2014](http://ape2015.eu/html/full_programm_2.html)


## Verwandte Initiativen

### Wellcome Trust

Der [Wellcome Trust hat im März 2014](http://blog.wellcome.ac.uk/2014/03/28/the-cost-of-open-access-publishing-a-progress-report/) einen Datensatz über seine finanzierten Artikel offengelegt. Mittels Auslagerung der Datenbereinigungsschritte an Dritte („Crowdsourcing“) gelang es innerhalb weniger Wochen, eine belastbare Basis über die Kosten je Artikel zu schaffen. Besonders beachtenswert ist die Verwendung von Publikations- und Repositorien-Identifier (DOI bzw PubMed Central ID), damit Nachweis, Zugang und Nachnutzung der finanzierten Artikel sichergestellt ist. Dieser Ansatz soll zugleich der Disambiguierung der bibliographischen Angaben dienen.

Tabelle:
https://docs.google.com/spreadsheets/d/1RXMhqzOZDqygWzyE4HXi9DnJnxjdp0NOhlHcB5SrSZo

### JISC Collections

Im Rahmen des Vorhabens "[Total Cost of Ownership](https://www.jisc-collections.ac.uk/News/Releasing-open-data-about-Total-Cost-of-Ownership/)" haben folgende britische Universitäten detaillierte Informationen auf Artikelebene bereitgestellt:

- [University of Warwick](http://dx.doi.org/10.6084/m9.figshare.1063704), 
- [University of Sussex](http://dx.doi.org/10.6084/m9.figshare.1066953), 
- [University of Liverpool](http://dx.doi.org/10.6084/m9.figshare.1083499),
- [Imperial](http://dx.doi.org/10.6084/m9.figshare.1086122),
- [University of Cambridge](http://dx.doi.org/10.6084/m9.figshare.987118),
- [Queen's University Belfast](http://dx.doi.org/10.6084/m9.figshare.997733),
- [University of Portsmouth](http://dx.doi.org/10.6084/m9.figshare.1297137).

Weitere britische Daten mit Visualisierungen: http://apc.ooz.cottagelabs.com/ ([Erläuterungen](http://jiscmonitor.jiscinvolve.org/wp/2014/11/11/apc-aggregation-data-model-and-analytical-usage-by-richard-jones/))
