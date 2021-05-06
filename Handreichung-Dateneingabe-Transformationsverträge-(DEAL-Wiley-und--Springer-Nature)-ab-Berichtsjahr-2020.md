## Einleitung

Mit der Verzeichnung von Kostendaten aus dem DEAL-Wiley-Vertrag wurde für das Berichtsjahr 2019 erstmalig der Versuch unternommen, reale Artikeldurchschnittskosten für Publikationen in hybriden Zeitschriften innerhalb eines Transformationsvertrags zu berichten, die sich aus der Relation von Publikationsaufkommen zu den DEAL-Vorauszahlungen auf Basis von Subskriptionausgaben ergeben. Herausforderungen für das Einüben des Verfahrens waren der Umgang mit der Halbjährlichkeit des Publizierens in DEAL-Wiley-Hybrid-Zeitschriften bei Vorauszahlung für das gesamte Jahr 2019, der Umgang mit opt-out-Artikeln sowie die spät vorliegenden Vergleichsrechnungen der MPDL Services GmbH. Für DEAL-Springer-Nature 2020 stellt sich die Situation wie folgt dar: Die Halbjährlichkeit betrifft hier die Artikel in den Open-Access-Zeitschriften, es gibt kostenpflichtige opt-out-Artikel, die Vergleichsrechnungen sind laut HRK-Rundschreiben 08/2021 für das Frühjahr 2021 angekündigt. Für die Verzeichnung der Kostendaten für die Hybrid-Zeitschriften aus den DEAL-Verträgen 2020 sieht es jedoch weniger komplex aus als in 2019. In Analogie zum letzten Jahr stellen wir folgendes Verfahren zur Diskussion:


## Mindestanforderung

* Die Daten beinhalten die Ausgaben je Artikel einer akademischen Einrichtung für die Veröffentlichung im Rahmen von Transformationsverträgen
* Die Daten sollen mittels [csv](http://de.wikipedia.org/wiki/CSV_(Dateiformat)) in einem maschinenlesbaren, plattformübergreifenden Format zur Verfügung gestellt werden.
* Es ist sichergestellt, dass die Daten unter einer [Open-Data-Commons](http://opendatacommons.org/)-Lizenz öffentlich verfügbar und nachnutzbar sind.
* Eine Ansprechpartnerin oder ein Ansprechpartner an der beisteuernden Einrichtung ist benannt.

Der Datensatz für Transformationsverträge wird aus den verteilten Tabellen der beitragenden Einrichtungen zusammengestellt, da die MPDL Services GmbH die an DEAL teilnehmenden Einrichtungen bislang nicht durch eine zentrale Datenlieferung unterstützen will. Um die Ausgaben vergleichbar zu machen, werden die Verlags- und Zeitschriftentitelansetzungen mittels automatischer Anreicherungsverfahren durchgeführt (CrossRef). Durch weitere Anreicherung der Nachweise mit Informationen z.B. aus dem disziplinären Repository [Europe PubMed Central](http://europepmc.org/) oder dem [DOAJ](https://doaj.org/) werden weitere Felder automatisch ausgefüllt.

Im Sinne der Sichtbarkeit und Nachnutzung werden die Datensätze über GitHub verfügbar gemacht. Die APC-Kostendaten aus den DEAL-Verträgen werden weiterhin im OpenAPC-Kerndatensatz verzeichnet und zusätzlich in der DEAL-Treemap visualisiert, um einen vollständigen Überblick über alle DEAL-Artikel der beteiligten Einrichtungen zu ermöglichen. Die Unschärfe wegen der vertragsbedingten Halbjährlichkeit des Publizierens in Springer-Nature-Zeitschriften 2020 wird für die Visualisierung in Kauf genommen. Die Publikations- und Kostendaten für die DEAL-Verträge Wiley und Springer Nature werden in einer gemeinsamen Treemap visualisiert.

* Soll es für Springer-Nature eine gesonderte DEAL-Treemap-Visualisierung geben oder soll es eine Treemap für alle DEAL-Verträge geben?
* Wie soll mit der Darstellung der Artikel in den Springer-Nature-OA-Zeitschriften 2020 verfahren werden?

## Datenschema

Das Datenschema für Artikel aus Transformationsverträgen entspricht weitestgehend dem bekannten OpenAPC-Datenschema. Jede Variable (Pflichtfelder und optionale Felder) bildet eine Spalte, und pro Artikel wird eine Zeile verwendet.

Eine Übersicht des Open-APC-Datenschemas ist [hier](https://github.com/OpenAPC/openapc-de/wiki/schema#openapc-data-set) zu finden. [Dieser Beitrag](https://github.com/OpenAPC/openapc-de/blob/2.11.0/data/unileipzig/Transparenz2015_UL.csv) der Universität Leipzig ist ein gutes Beispiel für eine Schema-konforme Einreichung.

### Pflichtfelder

Folgende Variablen sind obligatorisch:

`institution` &mdash; Name der Universität oder außeruniversitären Forschungseinrichtung

`period` &mdash; Jahresangabe gemäß Wiley-/Springer-Nature-Einzelnachweisrechnung (acceptance date)

`euro`  &mdash; Bei Publikationen in Gold-OA-Zeitschriften ist dies eine APC, die sich gemäß der [üblichen OpenAPC-Regeln](https://github.com/OpenAPC/openapc-de/wiki/Handreichung-Dateneingabe#zusammensetzung-der-gemeldeten-kosten) ergibt (der DEAL-Rabatt von 20% sollte entsprechend eingerechnet sein). Bei Publikationen in hybriden Zeitschriften ist hier eine sogenannte _Equivalent APC_ kalkulatorisch zu ermitteln ([siehe unten](https://github.com/OpenAPC/openapc-de/wiki/Handreichung-Dateneingabe-Transformationsvertr%C3%A4ge-(DEAL-Wiley)#hybrid-oa)).

`doi`  &mdash; Digital Object Identifier 

`is_hybrid`  &mdash; Wurde der Artikel in einer Wiley-/Springer-Nature-OA- oder -Hybrid-Zeitschrift veröffentlicht? Angabe FALSE oder TRUE.

### Optionale Felder

`opt_out` &mdash; Gibt an, ob es sich um einen Opt-Out-Artikel gemäß der der Einzelnachweisrechnung für Wiley oder Springer-Nature handelt. Nur erforderlich, falls alle hybriden DEAL-Artikel in einer gemeinsamen Tabelle übermittelt werden. Angabe FALSE oder TRUE.

## Zusammensetzung der gemeldeten Kosten aus dem DEAL-Transformationsverträgen Wiley und Springer-Nature

### Gold OA

Um das Meldeaufkommen zu minimieren, können die **Daten für die Artikel in Wiley- und Springer-OA-Zeitschriften** mit den Daten aus den Open-Access-Publikationsfonds zu den üblichen Zeiten an OpenAPC in einer csv- Datei bzw. Excel-Tabelle oder via GitHub übermittelt werden. Um Vergleichbarkeit zu gewährleisten, sollte sich der im Feld `euro` gemeldete Betrag auch für Artikel in den DEAL-OA-Zeitschriften gemäß den bisherigen OpenAPC-Regeln zusammensetzen (Bruttobetrag für den Artikel, keine eventuellen zusätzlichen Kostenpunkte, keine „Freiartikel“).

### Hybrid OA

Die Kosten pro Artikel in Wiley- und Springer-Nature-Hybrid-Zeitschriften (PAR Fees) werden von den teilnehmenden Einrichtungen kalkulatorisch ermittelt. Dazu wird die jeweils an den Subskriptionsausgaben orientierte Vorauszahlungsumme für den Verlag durch die Artikelanzahl in den jeweiligen Hybrid-Zeitschriften des Verlags geteilt, um die durchschnittlichen Kosten pro Artikel in den Hybrid-Zeitschriften pro Verlag zu berechnen (Summe der jährlichen Vorausszahlung / Anzahl der Artikel in Wiley- oder Springer-Nature-Hybrid-Zeitschriften mit acceptance date im entsprechenden Jahr). Für die Daten in DEAL-Zeitschriften ist das Feld `is_hybrid` auf TRUE zu setzen.

Bei der Kalkulation ist zu beachten, dass die DEAL-Verträge jeweils ein _Opt Out_ für Open Access vorsieht, d.h. Autor:innen können sich dafür entscheiden, Veröffentlichungen in hybriden Wiley-Zeitschriften nicht OA zu stellen. **Diese Artikel werden nicht in den Verlagsdashboards angezeigt, fließen aber dennoch in die Berechnung der PAR Fees mit ein!** Für die Meldung sollte daher nicht auf die Daten des Dashboards zurückgegriffen werden. Maßgeblich sind stattdessen die Vergleichsrechnungen der MDPL Services GmbH ("Publikationsanzahlbasierte Abrechung"), die für das Frühjahr 2021 für das Berichtsjahr 2020 der beiden DEAL-Verträge angekündigt sind. Diese Artikel sollten bei der Meldung an OpenAPC explizit gekennzeichnet werden, entweder durch Einfügen eines zusätzlichen Felds `opt_out` (siehe oben) oder durch Meldung der Opt-In/Opt-Out-Artikel in zwei getrennten Tabellen. 

 

