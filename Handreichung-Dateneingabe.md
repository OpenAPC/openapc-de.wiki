## Einleitung

OpenAPC ist ein Open-Data-Projekt zu Open-Access-Publikationsgebühren, bei dem sämtliche Daten von akademischen Einrichtungen oder Förderern auf freiwilliger Basis zur Verfügung gestellt werden. 
Wenn Sie diese Handreichung lesen, weil Sie in Erwägung ziehen, zum ersten Mal Daten im Namen Ihrer Institution beizusteuern, möchten wir Ihnen bereits im Voraus danken - ohne dieses Engagement könnte unser Projekt nicht bestehen! Bitte nehmen Sie sich etwas Zeit, um sich mit den folgenden Hinweisen vertraut zu machen. Wenn etwas unklar ist, zögern Sie nicht, nachzufragen (entweder über den Issue Tracker oder per Mail). Und das Wichtigste: Ihr Beitrag muss nicht perfekt sein - wir haben langjährige Erfahrung und die technischen Mittel, um viele Probleme auf unserer Seite zu beheben.


## Mindestanforderung

* Die Daten beinhalten die Ausgaben je Artikel einer akademischen Einrichtung für die Veröffentlichung in kostenpflichtigen Open-Access-Zeitschriften.
* Die Daten sollen mittels [csv](http://de.wikipedia.org/wiki/CSV_(Dateiformat)) in einem maschinenlesbaren, plattformübergreifenden Format zur Verfügung gestellt werden.
* Es ist sichergestellt, dass die Daten unter einer [Open-Data-Commons](http://opendatacommons.org/)-Lizenz öffentlich verfügbar und nachnutzbar sind.
* Eine Ansprechpartnerin oder ein Ansprechpartner an der beisteuernden Einrichtung ist benannt.

## Arten von Kostendaten
OpenAPC erhebt Kostendaten zu OA-Veröffentlichungen für die folgenden Publikationstypen:

1. Zeitschriftenartikel (Article Processing Charges, APCs)
2. Monographien (Gesamtbücher) (Book Processing Charges, BPCs)

OA-Gebühren für andere Publikationstypen (z. B. einzelne Buchkapitel oder Konferenzberichte) werden derzeit nicht erhoben.


## Datensatz

Der Datensatz baut auf bereits etablierte Melderoutinen an den einzelnen Einrichtungen im Rahmen der Publikationsfonds auf. Dies gilt insbesondere für Universitäten, die zusätzliche Förderungen durch die DFG im Rahmen des Programms [Open Access Publizieren](http://www.dfg.de/foerderung/programme/infrastruktur/lis/lis_foerderangebote/open_access_publizieren/) erhalten.

Der Datensatz wird aus den verteilten Tabellen der beitragenden Einrichtungen zusammengestellt. Um die Ausgaben vergleichbar zu machen, werden die Buch- und Zeitschriftentitelansetzungen mittels automatischer Anreicherungsverfahren durchgeführt (CrossRef). Durch weitere Anreicherung der Nachweise mit Informationen z.B. aus dem disziplinären Repository [Europe PubMed Central](http://europepmc.org/), dem [DOAJ](https://doaj.org) oder dem [DOAB](https://www.doabooks.org/) werden weitere Felder automatisch ausgefüllt.

Im Sinne der Sichtbarkeit und Nachnutzung wird der Datensatz über [GitHub](https://github.com/) verfügbar gemacht.

## Datenschema

Ihre übermittelte CSV-Datei sollte einem bestimmten Datenschema entsprechen, um sicherzustellen, dass sie alle von uns benötigten Informationen enthält. Jede Variable (Pflichtfelder und optionale Felder) des Schemas bildet eine Tabellenspalte und pro Artikel/Monographie wird eine Zeile verwendet. Welches Schema zu verwenden ist, hängt von der Art der Kostendaten ab, die Sie einreichen möchten:

* [Datenschema für Artikel (APCs)](https://github.com/OpenAPC/openapc-de/wiki/schema#openapc-data-set) 
* [Datenschema für Bücher (BPCs)](https://github.com/OpenAPC/openapc-de/wiki/schema#bpc-data-set) 

Wenn Sie Kostendaten für beide Publikationsarten bereitstellen möchten, empfehlen wir, zwei verschiedene Tabellen einzureichen.

[Dieser Beitrag](https://github.com/OpenAPC/openapc-de/blob/2.11.0/data/unileipzig/Transparenz2015_UL.csv) der Universität Leipzig ist ein gutes Beispiel für eine Schema-konforme Einreichung.

## Zusammensetzung der gemeldeten Kosten

Um Vergleichbarkeit zu gewährleisten, sollte sich der im Feld `euro` gemeldete Betrag gemäß folgender Regeln zusammensetzen:
* Alle gemeldeten Kosten sind grundsätzlich als Bruttowerte aufzufassen, modifizierende Faktoren wie Steuern oder Rabatte sollten in den Betrag inkludiert sein (Oder anders ausgedrückt: Es ist der APC-/BPC-Betrag maßgeblich, der letztlich den Haushalt einer Institution belastet hat). Mit Ausnahme des obligatorischen Feldes backlist_oa im BPC-Datensatz werden diese Einflüsse im Datensatz nicht gesondert erfasst , können aber in der Selbstdarstellung der Institution in Form einer README als Teil der Datenbereitstellung näher erläutert werden ([Beispiel](https://github.com/OpenAPC/openapc-de/blob/master/data/mpg/README.md)).
* Falls die Kosten für einen Artikel zwischem mehreren Institutionen aufgeteilt wurden (Splitting), sollte lediglich eine der Einrichtungen den Gesamtbetrag an OpenAPC melden. 
* Das Bruttoprinzip bezieht sich auschließlich auf die APC-/BPC-Kosten selbst. Zusätzliche Kostenpunkte wie _submission fees_ oder _page/colour charges_ sollten nicht im gemeldeten Betrag enthalten sein.
* Einige Zeitschriften erheben zusätzliche Gebühren, wenn nachträglich Korrekturen (Corrigenda) für publizierte Artikel veröffentlicht werden. Auch solche Beträge sind nicht Bestandteil einer APC im eigentlichen Sinne und sollten daher weder auf die APC-Kosten aufgeschlagen noch als eigenständige Einheit (falls eine separate DOI vergeben wurde) an OpenAPC gemeldet werden.
* Es werden nur solche Artikel aufgenommen, die dem "klassischen" APC-Modell entsprechen, d.h. OA-Publikation gegen direkte Zahlung eines Geldbetrags. Artikel aus alternativen Abrechnungsmodellen (z.B. RSC Vouchers/Offsetting-Verträge), bei denen ein Kostenbetrag lediglich a posteriori kalkuliert wurde, sollten keine Berücksichtigung finden.
* Es sollten nur Artikel mit einem positiven APC-Betrag gemeldet werden, also keine "Freiartikel" mit einem Betrag von 0€, die beispielsweise im Rahmen von Rabatten, für Reviewtätigkeiten oder als Kompensation gewährt werden.

Wie der Name des Feldes bereits ausdrückt, sollte die Währung des gemeldeten Betrags Euro (€) sein. Wenn die Buchhaltung Ihrer Einrichtung auf einer anderen Währung basiert, können Sie die Werte entweder selbst umrechnen (was wir empfehlen) oder die Währungskennung hinzufügen und uns den Vorgang überlassen. In diesem Fall könnten die Ergebnisse jedoch etwas ungenau sein, da wir mit durchschnittlichen Wechselkursen für den Berichtszeitraum arbeiten müssen. Wenn Sie Informationen über das genaue Zahlungsdatum für jeden Artikel haben, empfiehlt es sich, diese Informationen in die Spalte für den Zeitraum einzutragen (JJJJ-MM-TT) anstatt nur das Jahr, damit wir tagesaktuelle Wechselkurse zur Umrechnung verwenden können.

## Einreichung

Ihre CSV-Dateien können sie dem OpenAPC-Projekt auf 2 Arten zur Verfügung stellen:

1. Per Mail an `openapc at uni-bielefeld.de`
2. Per Pull Request direkt auf GitHub. Dieser Vorgang wird im Folgenden genauer erläutert. 

WICHTIGER HINWEIS: 
Wir bitten Sie, uns die Daten bei einer Ersteinreichnung nur per Mail zu schicken (Einreichungsweg 1), damit wir direkt eine offizielle Email-Adresse sowie eine Kontaktperson in Ihre Daten einpflegen können. Der Einreichungsweg „Pull Request“ kann ab der zweiten Einreichung genutzt werden, wobei Einreichungen per E-Mail natürlich auch weiterhin gerne vorgenommen werden können. 

### GitHub-Workflow: Hinzufügen einer neuen Institution

Um Daten erstmalig für eine Institution hinzuzufügen, sind die folgenden Schritte nötig:

1. [Registrierung](https://github.com/join) auf GitHub (kostenfrei) - der Nutzername sei im Folgenden als `YOURUsername` bezeichnet
2. Einen [Fork](https://help.github.com/articles/fork-a-repo) des Original-OpenAPC-Repositorys unter ihrem Benutzerkonto erstellen
3. Lokale Kopie (clone) des Forks auf ihrem Rechner anlegen
4. Neuen Ordner für die Institution im Verzeichnis `data` anlegen
5. Dateien in diesem Ordner ablegen
6. Kopie des lokal veränderten Repository auf GitHub veröffentlichen
7. per Pull Request die Aufnahme in die Datensammlung der Open APC Initiative beantragen

Nach der Registrierung und dem Fork führen sie die Schritte 3-6 auf ihrem lokalen Rechner folgendermaßen durch:

Erstellen einer lokale Kopie:

```
$ git clone https://github.com/YOURUsername/openapc-de.git
```

Neuen Ordner für ihre Institution hinzufügen:

```
$ cd openapc-de/data
$ mkdir YOURfolder
```
Die `csv`-Tabelle(n) in den Ordner `YOURfolder` kopieren:

```
$ cp YOURdata.csv openapc-de/data/YOURfolder
```

Add/Commit durchführen und in GitHub hochladen:

```
$ git add openapc-de/data/YOURfolder/
$ git commit -m "APC fees paid at my Institution from 2012 until 2014"
$ git push origin master
```

Um die Dateien im letzten Schritt 7 in das OpenAPC-Ausgangsrepository hinzuzufügen, muss ein [Pull Request](https://help.github.com/articles/using-pull-requests) gestellt werden.


### GitHub-Workflow: Aktualisieren Ihrer Daten

Um bereits existierende Daten einer Institution zu aktualisieren bzw. zu ergänzen, sind die folgenden Schritte nötig:

1. Lokales Repository auf den aktuellen Stand des Open-APC-Repository bringen (Details dazu [hier](https://help.github.com/articles/fork-a-repo/#keep-your-fork-synced))
2. Daten im Ordner der eigenen Institution verändern
4. Kopie des lokal veränderten Repository auf GitHub veröffentlichen
5. per Pull Request die Aufnahme in die Datensammlung der Open APC Initiative beantragen


## Anreicherung

Nach dem Pull Request (bzw. der Einreichung per Mail) werden die Daten vom OpenAPC-Projekt zunächst normalisiert und angereichert. Üblicherweise wird dazu zu jeder hochgeladenen CSV-Datei eine angereicherte Variante in ihrem Verzeichnis abgelegt, gekennzeichnet durch das Suffix `_enriched` im Dateinamen. Nach der Anreicherung werden die Daten in den OpenAPC-Datensatz aufgenommen, der anschließend eine neue Versionsnummer erhält.

Die Anreicherungsschritte umfassen:

- Verlags- und Zeitschriftentitelansetzung, Hinzufügen von ISSN- und Lizenzinformationen (CrossRef)
- Bestimmung von PMID und PMCID (Europe PubMed Central)
- Abgleich mit dem Web of Science und Speicherung der Datenbankidentnummer `ut`
- Abfrage, ob die Zeitschrift im DOAJ verzeichnet ist
- Hinzufügen einer möglichen Linking-ISSN 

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
