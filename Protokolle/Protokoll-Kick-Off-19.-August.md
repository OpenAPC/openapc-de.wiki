# Ergebnisprotokoll Video/Telko APC :euro:

19.8. 15 bis 16Uhr10. 

## Empfehlung

Es besteht Bedarf an einer Darstellung für Entscheidungsträgerinnen und -träger an den Einrichtungen, welche kurz die Zielvorstellung aufgreift, das Vorgehen beschreibt und eine Aufwandsabschätzung beinhaltet. Entscheidend seien Argumente für die Veröffentlichung der Kosteninformationen im Sinne des Open Data.

Die Darstellung solle insbesondere:

- auf bereits bestehende Praxen der Meldung der Erwerbungsausgaben im Rahmen der DBS hinweisen,
- betonen, dass die Begleichung der APCs eine umfangreiche, öffentlich finanzierte Infrastrukturaufwendung ist,
- verwandte Initiativen und Datensätze anderer Forschungsstandorte, etwa der University of Cambridge, benennen.

Die Sprecher der DINI AG EPUB hätten sich bereit erklärt, eine diesbezügliche Empfehlung zu unterstützen.

To Do: Verfassen einer Empfehlung für Entscheidungsträgerinnen und -träger.

## Pflichtfelder

### Konkretisierungswünsche

`Institution` &mdash; Name der Forschungseinrichtung, die die Rechnung beglichen hat. Eine Differenzierung nach Fakultät oder Institut soll ebenso wenig geschehen wie eine Aufteilung bei Mischfinanzierung.

`Period` &mdash; nicht beschränkt auf einen Zeitraum.

`EURO` &mdash; Rechnungsbetrag inklusive Rabatte und Steuern, die den Hauhalt der bezahlenden Einrichtung belastet. Besondere Vereinbarungen mit Verlagen, etwa Vorauszahlmodelle mit Rabatten, werden im Datensatz nicht gesondert erfasst. Diese können aber in der Selbstdarstellung des Publikationsfonds in Form einer `README` als Teil der Datenbereitstellung erläutert werden

`Publisher`, `Journal`, `ISSN.1`, `ISSN.2` &mdash; Wenn eine über CrossRef registrierte DOI im Datensatz dokumentiert ist, werden diese Angaben zugunsten der durch CrossRef verwendeten Ansetzungsformen überschrieben.

### zusätzliche Felder

`indexed_in_doaj` &mdash; Zeitschrift im DOAJ. Wert: TRUE oder FALSE. Dies ist automatisch zu ermitteln ([Entwurf](https://gist.github.com/njahn82/170a70017c7dc3ce01dc))

Förderkennzeichen: Ein zusätzliches Förderkennzeichen, etwa wenn die Veröffentlichung aus dem Programm Open-Access-Publizieren gefördert wurde, ist im Gesamtdatensatz derzeit nicht beabsichtigt.

## Veröffentlichung

### GitHub-Clients

Versionskontrolle über GitHub unterstützen auch Desktop-Anwendungen für [Windows](https://windows.github.com/) oder [Mac OS](https://mac.github.com/)

### Lizenz

Die Lizenz soll die Pflicht zur Quellennennung und *sharealike* berücksichtigen. Daher findet die [ODC Open Database License (ODbL)](http://opendatacommons.org/licenses/odbl/summary/) weiterhin Anwendung.
 
## Zeitplan:

Zur Open-Access-Woche (20. - 26.10.): Öffentlicher Call-for-Participation und Ankündigung der bis dahin gemeldeten Datensätze

Bis zum 15. Februar 2015: Bereitstellung verteilte Datensätze 2013-2014 für DFG-Ausschreibung "Open-Access-Publizieren" in GitHub.
