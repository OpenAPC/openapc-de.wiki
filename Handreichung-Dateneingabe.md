
## Mindestanforderung

* Die Daten beinhalten die Ausgaben je Artikel einer akademischen Einrichtung für die Veröffentlichung in kostenpflichtigen Open-Access-Zeitschriften.
* Die Daten sollen mittels [csv](http://de.wikipedia.org/wiki/CSV_(Dateiformat)) in einem maschinenlesbaren, plattformübergreifenden Format zur Verfügung gestellt werden.
* Es ist sichergestellt, dass die Daten unter einer [Open-Data-Commons](http://opendatacommons.org/)-Lizenz öffentlich verfügbar und nachnutzbar sind.
* Eine Ansprechpartnerin, ein Ansprechpartner an der beisteuernden Einrichtung ist benannt.

## Datensatz

Der Datensatz baut auf bereits etablierte Melderoutinen an den einzelnen Einrichtungen im Rahmen der Publikationsfonds auf. Dies gilt insbesondere für Universitäten, die zusätzliche Förderungen durch die DFG im Rahmen des Programms [Open Access Publizieren](http://www.dfg.de/foerderung/programme/infrastruktur/lis/lis_foerderangebote/open_access_publizieren/) erhalten.

Der Datensatz besteht aus verteilten Tabellen der beitragenden Einrichtungen. Um die Ausgaben vergleichbar zu machen, werden die Verlags- und Zeitschriftentitelansetzungen mittels automatischer Anreicherungsverfahren in einer Tabelle disambiguiert. Durch die Anreicherung der Nachweise mit Informationen z.B. aus dem disziplinären Repository [Europe PubMed Central](http://europepmc.org/) sollen weitere Variablen wie Datum der Einreichung, Volltextversionen oder Lizenz sukzessive ergänzt werden.

## Datenschema

Jede Variable (Pflichtfelder und optionale Felder) bildet eine Spalte, und pro Artikel wird eine Zeile verwendet.

Sie finden eine [[Übersicht|schema]] des Open-APC-Datenschemas im Wiki und ein Muster für die Datenablieferung im Ordner [/data/template](https://github.com/OpenAPC/openapc-de/tree/master/data/template).

Wenn ein Wert nicht verfügbar ist, machen Sie dies bitte mit `NA` kenntlich.

### Pflichtfelder

Folgende Variablen sind obligatorisch:

`institution` &mdash; Name der Universität oder außeruniversitären Forschungseinrichtung

`period` &mdash; Jahr der Rechnungsbezahlung

`euro`  &mdash; Rechnungsbetrag inklusive Rabatte und Steuern, die den Hauhalt der bezahlenden Einrichtung belastet. Besondere Vereinbarungen mit Verlagen, etwa Vorauszahlmodelle mit Rabatten, werden im Datensatz nicht gesondert erfasst. Diese können aber in der Selbstdarstellung des Publikationsfonds in Form einer README als Teil der Datenbereitstellung erläutert werden

`doi`  &mdash; Digital Object Identifier. 

`is_hybrid`  &mdash; Wurde der Artikel in einer kostenpflichtigen Zeitschrift veröffentlicht? Angabe FALSE oder TRUE.

### Optionale Felder

Bei Veröffentlichungen, die über keine in CrossRef-registrierte DOI verfügen, sind die optionalen Felder ebenfalls anzugeben. 

`publisher` &mdash; Verlag

`journal_full_title` &mdash; Titel der Zeitschrift

`issn` &mdash; International Standard Serial Numbers 

`issn_print` &mdash; ISSN der print Ausgabe

`issn_electronic` &mdash; ISSN der elektronische Ausgabe

`license_ref` &mdash; Lizenzangabe

`indexed_in_crossref` &mdash; Registriegung der DOI bei CrossRef? Angabe: FALSE 

Bei Veröffentlichungen, die über **keine DOI*** verfügen, sind ist folgendes Feld ebenfalls anzugeben. 

`url` &mdash; URL zum Artikel, wenn keine DOI vorhanden ist.

## Veröffentlichung

Im Sinne der Sichtbarkeit und Nachnutzung wird der Datensatz über [GitHub](https://github.com/) verfügbar gemacht. Die [Registrierung](https://github.com/join) ist kostenfrei. 

> Bei Fragen und Problemen können Sie sich an openapc at uni-bielefeld.de wenden.

### GitHub-Workflow: Hinzufügen einer neuen Institution

Um Daten einer weiteren Institution hinzuzufügen, sind die folgenden Schritte nötig:

1. Kopie des Open-APC-Repository erstellen
2. einen neuen Ordner für die Institution anlegen
3. Daten in diesem Ordner ablegen
4. Kopie des lokal veränderten Repository auf GitHub veröffentlichen
5. per Pull Request die Aufnahme in die Datensammlung der Open APC Initiative beantragen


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


### GitHub-Workflow: Aktualisieren Ihrer Daten

Um bereits existierende Daten einer Institution zu aktualisieren bzw. zu ergänzen, sind die folgenden Schritte nötig:

1. Lokales Repository auf den aktuellen Stand des Open-APC-Repository bringen
2. Daten im Ordner der eigenen Institution verändern
4. Kopie des lokal veränderten Repository auf GitHub veröffentlichen
5. per Pull Request die Aufnahme in die Datensammlung der Open APC Initiative beantragen


## Anreicherung

Nach dem Pull Request werden die Daten in das Ausgangsrepository aufgenommen. Durch [DOI Content Negotiation](http://crosscite.org/cn/) werden Verlags- und Zeitschriftentitelansetzung normalisiert und die ISSNs hinzugefügt. Wenn kein Nachweis in CrossRef besteht, gilt die Ausgangsbezeichnung.

Weitere Anreicherungsschritte umfassen:

- PMID und PMCID mittels Europe PubMed Central Anfrage
- Abgleich mit dem Web of Science und Speicherung der Datenbankidentnummer `UT`

## Lizenz

Derzeit findet folgende Lizenz Anwendung:

> Datasets are made available under the Open Database License: http://opendatacommons.org/licenses/odbl/1.0/. Any rights in individual contents of the database are licensed under the Database Contents License: http://opendatacommons.org/licenses/dbcl/1.0/

## Contributor

Alle Beiträgerinnen und Beiträger werden [namentlich](https://github.com/OpenAPC/openapc-de#contributors) genannt.

## Nachnutzung

Anwendungsbeispiele wie [Visualisierungen](http://njahn82.github.io/unibiAPC/#unide) oder Beispielauswertungen sollen die Nachnutzung motivieren. 
Mögliche weitere Kandidaten:

- Standardisierte Reportingskripte mittels R
- Sichtbarmachung mittels des [Europe PMC External Link Service](http://blog.europepmc.org/2013/07/new-europe-pmc-external-links-service.html)
