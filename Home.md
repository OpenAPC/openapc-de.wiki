## Projektwiki Offenlegung von Artikelkosten (APC) in Open-Access-Zeitschriften

### [Überblick (README)](../blob/master/README.md)

Die Readme ist als dynamisches `RMarkdown` Dokument verfasst. In der [README.Rmd](../blob/master/README.Rmd) findet sich also auch der Quellcode für die Erstellung der Abbildungen anhand des Datensatzes. Um Abbildungen in `R` zu aktualisieren:

```{r}
require(knitr)
require(ggplot2)

knit("README.Rmd")
```

### Ziel 

Das Ziel des Vorhabens ist es, 

- einen einrichtungsübergreifenden Datensatz über die Ausgaben der deutschen Wissenschaftseinrichtungen für Veröffentlichungen in reinen Open-Access-Zeitschriften unter verbindlichen Lizenzbedingungen zu veröffentlichen,

- die Berichterstattung der Kosten transparent und nachvollziehbar zu gestalten,

- eine Community-of-Practice für den Umgang mit Publikationskosten an wissenschaftlichen Informationsinfrastrukturen zu bilden.

### Dokumentationen

[Handreichung Dateneingabe](../wiki/Handreichung-Dateneingabe)

[Stand und Arbeitsplanung (6. Februar 2015)](../wiki/Stand-und-Arbeitsplan)
### Virtuelle Treffen 

[Protokoll 19. August 2014](../wiki/Protokoll-Kick-Off-19.-August)

[Protokoll 11. - 12. Februar 2015](../wiki/Ergebnisprotokoll-11-bzw.-12.-Februar-2015)

### Dissemination
(bitte ergänzen)

* [Ankündigungen](../wiki/Ank%C3%BCndigungen)

**Beiträge über das Vorhaben** 

* [Marco Tullney: Transparenz für Kosten von Open-Access-Publikationen, TIBBlog, 27.08.2014](http://blogs.tib.eu/wp/tib/2014/08/27/transparenz-fuer-kosten-von-open-access-publikationen/)
* [Marco Tullney: Zahlungen für Open-Access-Artikel aus dem Publikationsfonds veröffentlicht, TIBBlog, 15.09.2014
](http://blogs.tib.eu/wp/tib/2014/09/15/zahlungen-fuer-open-access-artikel-aus-dem-publikationsfonds-veroeffentlicht/)
* [Heinz Pampel: Offenlegung von Open-Access-Publikationsgebühren in Deutschland, wisspub, 7.11.2014](http://wisspub.net/2014/11/07/offenlegung-von-open-access-publikationsgebuhren-in-deutschland/)
* [Uli Herb: Die Kosten des wissenschaftlichen Publizierens, telepolis, 20. November 2014](http://www.heise.de/tp/artikel/43/43350/1.html)

**Vorträge mit Bezug zum Vorhaben**

* [Marco Tullney: OpenAPC. Open-Access-Publikationskosten als Open Data. Zürich, Open-Access-Tage 2015](http://doi.org/10.5281/zenodo.30657)
* [Heinz Pampel: Open-Access-Publikationsfonds – strategisches Instrument der Informationsinfrastruktur. Jülich – Helmholtz Open Science Workshop 2014. Jülich, 30.09.2014](http://de.slideshare.net/heinzpampel/openaccesspublikationsfonds-strategisches-instrument-der-informationsinfrastruktur)
* [Dirk Pieper: OpenAPC, Open Science Days 2014, 14.10.2014](http://pubman.mpdl.mpg.de/pubman/item/escidoc:2062425/component/escidoc:2062471/open_apc.pdf)
* [Dirk Pieper: Perspective of a Customer:Handling APCs at an Academic Institution, APE, 20.01.2014](http://ape2015.eu/html/full_programm_2.html)
