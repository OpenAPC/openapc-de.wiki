## Ziel 

Das Ziel des Vorhabens ist es, 

- einen einrichtungsübergreifenden Datensatz über die Ausgaben der deutschen Wissenschaftseinrichtungen für Veröffentlichungen in reinen Open-Access-Zeitschriften unter verbindlichen Lizenzbedingungen zu veröffentlichen,

- die Berichterstattung der Kosten transparent und nachvollziehbar zu gestalten,

- eine Community-of-Practice für den Umgang mit Publikationskosten an wissenschaftlichen Informationsinfrastrukturen zu bilden.

## Verwandte Initiativen

Der [Wellcome Trust hat im März 2014](http://blog.wellcome.ac.uk/2014/03/28/the-cost-of-open-access-publishing-a-progress-report/), einen Datensatz über seine finanzierten Artikel offengelegt. Mittels Auslagerung der Datenbereinigungsschritte an Dritte („Crowdsourcing“) konnte innerhalb weniger Wochen eine belastbare Basis über die Kosten je Artikel geschaffen werden. Besonders beachtenswert ist zudem, dass durch die Angabe von Publikations- und Repositorien-Identifier (DOI bzw PubMed Central ID) der Nachweis, Zugang und die Nachnutzung der finanzierten Artikel sichergestellt wird.

https://docs.google.com/spreadsheets/d/1RXMhqzOZDqygWzyE4HXi9DnJnxjdp0NOhlHcB5SrSZo/edit?pli=1#gid=0


## Open Data

Die Datenerstellung und -bereitstellung soll den Prinzipien des [Open Data](http://okfn.de/opendata/) folgen und diese umsetzen.

## Erstellung

Die Datenerstellung setzt auf bereits etablierte Melderoutinen an den einzelnen Einrichtungen in Rahmen ihrer Publikationsfonds auf. Dies gilt insbesondere für Universitäten, die zusätzliche Förderungen durch die DFG im Rahmen des Programms [Open Access Publizieren](http://www.dfg.de/foerderung/programme/infrastruktur/lis/lis_foerderangebote/open_access_publizieren/) erhalten.

Die Ausgangsdatei kann mit jeder herkömmlichen Tabellenkalkulation erstellt werden (z.B. Excel, Google Docs, LibreOffice Calc oder Texteditor). Die Tabelle soll im csv-Format gespeichert werden.

Folgende Variablen sind obligatorisch:

`Ìnstitution`-- Name der Universität oder außeruniversitären Forschungseinrichtung

`Periode` -- Jahr der Rechnungsbezahlung

`ÈURO` -- Kosten in EURO je Artikel inklusive Steuer

`DOI` -- Digital Object Identifier. 

`Verlag`-- Verlag

`Journal`-- Zeitschrift

`ÌSSN.1` -- ISSN

`ÌSSN.2`-- ISSN alternative / elektronische Ausgabe

Wenn zusätzlich ein Nachweis in einem offen zugänglichen Nachweissystem, z.B Repository, CRIS oder Hochschulbibliographie, besteht:

`base.url` -- Homepage des Services

`record.id` -- Identnummer des Eintrags

### Umgang mit fehlenden Werten

Wenn ein Wert nicht vorhanden ist, bitte dies mit `NA`ausfüllen.
