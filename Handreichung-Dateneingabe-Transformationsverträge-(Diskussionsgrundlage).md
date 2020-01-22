
## Mindestanforderung

* Die Daten beinhalten die Ausgaben je Artikel einer akademischen Einrichtung für die Veröffentlichung im Rahmen von Transformationsverträgen
* Die Daten sollen mittels [csv](http://de.wikipedia.org/wiki/CSV_(Dateiformat)) in einem maschinenlesbaren, plattformübergreifenden Format zur Verfügung gestellt werden.
* Es ist sichergestellt, dass die Daten unter einer [Open-Data-Commons](http://opendatacommons.org/)-Lizenz öffentlich verfügbar und nachnutzbar sind.
* Eine Ansprechpartnerin oder ein Ansprechpartner an der beisteuernden Einrichtung ist benannt.

## Datensatz

Im Vergleich zu APCs in Open-Access- sowie in Hybrid-Zeitschriften gibt es für Kosten, die für Artikel im Rahmen von Transformationsverträgen anfallen, noch keine etablierten Melderoutinen. OpenAPC hat im Rahmen des INTACT-Projekts für Daten aus Transformationsverträgen bereits einen zusätzlichen [Datensatz](https://github.com/OpenAPC/openapc-de/tree/master/data/transformative_agreements) geschaffen ([Visualisierung](https://treemaps.intact-project.org/apcdata/transformative-agreements/)), allerdings beinhalten bislang nur wenige vom FWF gemeldete Daten Kosteninformationen. Im Zuge der aktuellen Förderphase durch das BMBF beabsichtigt OpenAPC, ab 2020 Artikel aus Transformationsverträgen mit Kosteninformationen pro Artikel und teilnehmender Institution zu verzeichnen.
Dies steht im Einklang mit aktuellen Empfehlungen ([Expert Group to the European Commission](https://doi.org/10.2777/836532), [European University Association](https://eua.eu/component/attachments/attachments.html?id=358), [Coalition S / Plan S](https://www.coalition-s.org/principles-and-implementation/)), die die Notwendigkeit von Kostentransparenz auch in Transformationsverträgen betonen. Zudem sind Kostendaten für die Transformation von Erwerbungsbudgets und die Entwicklung von Kostenverteilungsmodellen auf lokaler und nationaler Ebene relevant. Mit dem DEAL-Wiley-Abschluss liegt erstmals ein flächendeckender Transformationsvertrag in Deutschland vor.

Der Datensatz für Transformationsverträge wird aus den verteilten Tabellen der beitragenden Einrichtungen zusammengestellt  Um die Ausgaben vergleichbar zu machen, werden die Verlags- und Zeitschriftentitelansetzungen mittels automatischer Anreicherungsverfahren durchgeführt (CrossRef). Durch weitere Anreicherung der Nachweise mit Informationen z.B. aus dem disziplinären Repository [Europe PubMed Central](http://europepmc.org/) oder dem [DOAJ](https://doaj.org/) werden weitere Felder automatisch ausgefüllt.

Wie auf den Open-Access-Tagen 2019 (https://zenodo.org/record/3472208#.XihMkSNCe70) diskutiert, werden die Daten aus den DEAL-Wiley-Hybridzeitschriften im Datensatz für Transformationsverträge verzeichnet, die Daten für DEAL-Wiley-Open-Access-Zeitschriften im OpenAPC-Kerndatensatz. Dies trägt dem Umstand Rechnung, dass APCs und PAR Fees unterschiedlich sind. Verbindendes Element ist jedoch, dass sie jeweils (Durchschnitts-) Kosten pro Artikel repräsentieren. 

Im Sinne der Sichtbarkeit und Nachnutzung wird der Datensatz über GitHub verfügbar gemacht.

## Datenschema

Das Datenschema für Artikel aus Transformationsverträgen entspricht dem bekannten OpenAPC-Datenschema. Jede Variable (Pflichtfelder und optionale Felder) bildet eine Spalte, und pro Artikel wird eine Zeile verwendet.

Eine Übersicht des Open-APC-Datenschemas ist [hier](https://github.com/OpenAPC/openapc-de/wiki/schema) zu finden. [Dieser Beitrag](https://github.com/OpenAPC/openapc-de/blob/2.11.0/data/unileipzig/Transparenz2015_UL.csv) der Universität Leipzig ist ein gutes Beispiel für eine Schema-konforme Einreichung.

### Pflichtfelder

Folgende Variablen sind obligatorisch:

`institution` &mdash; Name der Universität oder außeruniversitären Forschungseinrichtung

`period` &mdash; Jahr der Rechnungsbezahlung

`euro`  &mdash; Rechnungsbetrag, der den Haushalt der bezahlenden Einrichtung belastet.

`doi`  &mdash; Digital Object Identifier 

`is_hybrid`  &mdash; Wurde der Artikel in einer subskriptionspflichtigen Zeitschrift veröffentlicht? Angabe FALSE oder TRUE.

### Optionale Felder

Wir gehen davon aus, dass es im Rahmen von Transformationsverträgen keine Artikel ohne DOI geben wird, daher müssen keine zusätzlichen Daten angegeben werden.

## Zusammensetzung der gemeldeten Kosten aus dem DEAL-Wiley-Transformationsvertrag

Grundlage für die an OpenAPC gemeldeten Kosten sind die für die teilnehmenden Einrichtungen von der MPDL Services GmbH ausgestellten Rechnungen. Laut bisherigem Informationsstand sollen die ersten Rechnungen Anfang 2020 vorliegen. 

Um das Meldeaufkommen zu minimieren, können die **Daten für die Artikel in Wiley-OA-Zeitschriften** mit den Daten aus den Open-Access-Publikationsfonds zu den üblichen Zeiten an OpenAPC übermittelt werden.
Um Vergleichbarkeit zu gewährleisten, sollte sich der im Feld `euro` gemeldete Betrag auch für Artikel in Wiley-OA-Zeitschriften gemäß den bisherigen OpenAPC-Regeln zusammensetzen (Bruttobetrag für den Artikel, keine eventuellen zusätzlichen Kostenpunkte, keine „Freiartikel“).

Die **Kosten für Artikel in Wiley-Hybrid-Zeitschriften** (PAR Fees) werden über Vergleichsrechnung zu den vorausgezahlten Subskriptionsausgaben ermittelt. Dabei wird die Anzahl der Hybrid-Publikationen der jeweiligen Einrichtung (nach Maßgabe des „corresponding authors“) mit einem Betrag multipliziert, der sich aus PAR Fee (2750 EURO), Service Fee (150 EUR) plus MwSt. zusammensetzt.Dabei können zwei Fälle eintreten: 

1. Eine Einrichtung hat für einen höheren Betrag publiziert, als sie über ihre bisherigen Subskriptionsausgaben voraus bezahlt hat. In diesem Fall könnte die Einrichtung freiwillig nachzahlen.
2. Eine Einrichtung hat für einen niedrigeren Betrag publiziert, als sie über ihre Subskriptionsausgaben voraus bezahlt hat. In diesem Fall kann eine (teilweise) Rückerstattung erfolgen, falls die MPDL Services GmbH einen Überschuss erwirtschaftet haben sollte. 

Wenn eine an DEAL-Wiley teilnehmende Einrichtung in Fall 1 für sich ausschließen kann, freiwillig nach zu zahlen, teilt sie die nach Subskriptionsausgaben vorausbezahlte Summe durch die Anzahl ihrer in der Vergleichsrechnung aufgeführten Anzahl der Artikel, um die tatsächlichen Kosten pro Artikel in einer Periode zu berechnen. Diese kalkulierten Kosten pro Artikel können dann zusammen mit den anderen Kostendaten an OpenAPC gemeldet werden. Im Datensatz wird ggf. vermerkt, dass die Kosten pro Hybrid-Artikel unter diesen Rahmenbedingungen berechnet wurden.

In Fall 2 melden die teilnehmenden Einrichtungen ihre kalkulierten, tatsächlichen Kosten pro Wiley-Hybrid-Artikel erst dann, wenn sie wissen, ob sich ihr nach Subskriptionen vorausbezahlter Betrag um einen Rückerstattungsbetrag reduziert. Diese Einrichtungen können entscheiden, ob sie ihre APC-Daten in ihrem üblichen Turnus an OpenAPC melden, oder ob sie alle Kostendaten in einem Vorgang an OpenAPC melden, wenn sie ihre Kosten für die Wiley-Hybrid-Arikel berechnen konnten.