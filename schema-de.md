# OpenAPC Daten-Schemata

Die folgenden Schemata beschreiben die von der OpenAPC-Initiative aggregierten Datensätze. Jede Zeile entspricht einer Spalte in der entsprechenden CSV-Datei. Zurzeit werden 4 Datensätze gepflegt:
1. APC-Datensatz (für APCs auf Basis der einzelnen Veröffentlichungen)
2. BPC-Datensatz (für BPCs auf Basis der einzelnen Veröffentlichungen)
3. Transformative Agreements (TA)-Datensatz (für Zeitschriftenartikel, die im Rahmen von Transformationsverträgen und anderen Verlagsvereinbarungen veröffentlicht wurden, wie etwa Springer Compact oder DEAL)
4. Contracts-Datensatz (zentrale Erfassung von Vertragsmetadaten und Kosteninformationen)

## APC-Datensatz

* Art der Veröffentlichung: Zeitschriftenartikel
* Kostendaten: pro Publikation, obligatorisch
* [CSV-Datei](https://github.com/OpenAPC/openapc-de/blob/master/data/apc_de.csv) 
* [Treemap-Visualisierung](https://treemaps.openapc.net/apcdata/openapc/) 

Dies ist der ursprüngliche OpenAPC-Datensatz, hier werden Kostendaten zu Article Processing Charges (APCs) pro Veröffentlichung aggregiert. Der APC-Datensatz enthält ausschließlich Artikel, die eigenständig mit APCs bezahlt wurden und keiner vertraglichen Vereinbarung zugeordnet werden können. Er besteht aus 18 Metadatenfeldern, von denen 5 bei der Übermittlung von Daten obligatorisch sind.

### Obligatorische und zusätzliche Spalten

Nur die ersten 5 Spalten sind immer **Pflichtfelder**. Die 4 als **„Backup“** gekennzeichneten Spalten sind nur dann erforderlich, wenn mindestens einer der Artikel in einer Beitragstabelle keinen zugewiesenen DOI hat. In diesem Fall müssen die Artikel ohne DOI (und nur diese) diese 4 Datenfelder als zusätzliche Informationen ausweisen ([Beispiel](https://github.com/OpenAPC/openapc-de/blob/2.11.0/data/unileipzig/Transparenz2015_UL.csv)).

Wenn Sie zusätzliche Kosten melden wollen, können Sie entsprechende Datenfelder anhängen. Sie können dies tun, indem Sie Ihre Tabelle um eine Auswahl an Datenfelder aus dem Datensatz „Zusatzkosten“ erweitern.

|Spalte	   |Beschreibung	|Quelle	| Erforderlich? |
|:--------------|:-----------------|:--------------------| :----|
institution | übergeordnete Institution, welcher die gemeldeten Kosten zugeordnet sind, z.B. "Universität Bielefeld" | none | obligatorisch
period | Jahr der APC-Zahlung (YYYY) | none | obligatorisch
euro | der gezahlte APC-Betrag in EURO, inkl. MwSt und eventueller Rabatte | none	| obligatorisch
doi | Digital Object Identifier | none | obligatorisch
is_hybrid | zeigt an, ob der Artikel in einer hybriden Zeitschrift (TRUE) oder in einer vollständigen/Gold Open-Access-Zeitschrift (FALSE) veröffentlicht wurde | none | obligatorisch
publisher | Name des Verlags, der die Gebühr erhoben hat | CrossRef | backup
journal_full_title | vollständiger Name der Zeitschrift, die den Artikel enthält | CrossRef | backup
issn | International Standard Serial Number | CrossRef | backup
issn_print | International Standard Serial Number - print version | CrossRef | nein
issn_electronic | International Standard Serial Number - electronic version | CrossRef | nein
issn_l | Linking International Standard Serial Number | ISSN International Centre | nein
license_ref | Lizenz, unter welcher der Artikel veröffentlicht wurde | CrossRef | nein
indexed_in_crossref | zeigt an, ob der Beitrag bei der DOI-Agentur CrossRef registriert ist (TRUE/FALSE) | CrossRef | nein
pmid | ID für Metadatensätze, die in Europe Pubmed Central (Europe PMC) indiziert sind | Europe PMC | nein
pmcid | ID für Artikel, die in der Volltextsammlung von Europe PubMed Central verfügbar sind | Europe PMC | nein
ut | Web of Science Unique Item ID | Web of Science | nein
url | URL zum Artikel, wenn kein DOI verfügbar ist | none | backup
doaj | zeigt an, ob die Zeitschrift im Directory of Open Access Journals indiziert ist (TRUE/FALSE) | DOAJ | nein

## Zusatzkosten-Datensatz

* Art der Veröffentlichung: Zusatzkosten zu Zeitschriftenartikeln
* Kostendaten: verknüpft mit einzelnen Publikationenaus dem APC- oder TA-Datensatz
* [CSV-Datei](https://github.com/OpenAPC/openapc-de/blob/master/data/additional_costs.csv)

Der Datensatz „Zusatzkosten“ ist nicht als eigenständiger Datensatz angedacht, sondern wird verwendet um den APC- und den TA-Datensatz mit Zusatzkosten anzureichern. 

|Spalte	   |Beschreibung	|Quelle	| Erforderlich? |
|:--------------|:-----------------|:--------------------| :----|
doi | Verknüpfung mit einer existierenden DOI im APC-Datensatz | none | obligatorisch
colour charge | Zusatzkosten für Farbabbildungen, inkl. MwSt | none | nein
cover charge | Zusatzkosten für die Präsentation eines Artikels auf dem Zeitschriftencover / Cover-Abbildung, inkl. MwSt | none | nein
page charge | Zusatzkosten für Überlänge / Überlängenaufschlag, inkl. MwSt | none | nein
permission | Abdrucklizenz / Gebühren für die Wiederverwendung z.B. einer Abbildung aus einer anderen bereits veröffentlichten Publikation, inkl. MwSt | none | nein
reprint | Gebühren für den Reprint von Publikationen, inkl. MwSt | none | nein
submission fee | Gebühr für die Einreichung eines Artikels, inkl. MwSt | none | nein
payment fee | Zusatzkosten für Transaktionen (Bankgebühren, Aufschlag für Zahlungen per Kredikarte), inkl. MwSt | none | nein
other | sonstige Zusatzkosten (bspw. Übersetzungsgebühr, Gebühren für Abstracts, etc.), inkl. MwSt | none | nein

## BPC-Datensatz

* Art der Veröffentlichung: Bücher/Monographien (keine Einzelkapitel)
* Kostendaten: pro Publikation, obligatorisch
* [CSV-Datei](https://github.com/OpenAPC/openapc-de/blob/master/data/bpc.csv) 
* [Treemap-Visualisierung](https://treemaps.openapc.net/apcdata/bpc/) 

Dieser Datensatz sammelt Daten zu BPCs (Book Processing Charges). Er besteht aus 13 Feldern, von denen 5 obligatorisch sind.

### Obligatorische und zusätzliche Spalten

Die ersten 5 Spalten sind **Pflichtfelder**. Die Spalte *„isbn“* ist als **„Backup“** gekennzeichnet und wird benötigt, wenn dem Buch kein DOI zugeordnet ist. Da die Verwendung von DOIs bei Büchern nicht so weit verbreitet ist wie bei Zeitschriftenartikeln, geben wir zwei zusätzliche Empfehlungen für die Eingabe von Daten:

* Die Spalte *book_title* ist als **empfohlen** gekennzeichnet. Sie ist nicht unbedingt erforderlich, aber wenn Sie Zugang zu dieser Art von Informationen haben, könnte es hilfreich sein, sie der Tabelle hinzuzufügen.
* Bücher können je nach Publikationsform (Hardcover, Softcover, PDF, epub...) eine Vielzahl von ISBNs haben. Wenn Ihre Originaldaten Felder für mehr als einen ISBN-Typ vorsehen, empfehlen wir, sie alle aufzunehmen. Es ist nicht erforderlich, die zusätzlichen Spalten entsprechend zu benennen, ein allgemeines Schema (isbn_1, isbn_2...) reicht aus.



|Spalte	   |Beschreibung	|Quelle	| Erforderlich? |
|:--------------|:-----------------|:--------------------| :----|
institution | übergeordnete Institution, welcher die gemeldeten Kosten zugeordnet sind,z.B. "Universität Bielefeld" | none	| obligatorisch
period | Jahr der BPC-Zahlung (YYYY) | none | obligatorisch
euro | der gezahlte BPC-Betrag in EURO, inkl. MwSt und eventueller Rabatte | none	| obligatorisch
doi | Digital Object Identifier | none | obligatorisch
backlist_oa | Wurde das Buch von Anfang an Open Access veröffentlicht (FALSE) oder war es bereits Teil der Backlist eines Verlags und wurde nachträglich Open Access (TRUE)? | none	| obligatorisch
publisher | Name des Verlags, der die Gebühr erhoben hat | CrossRef | nein
book_title | Titel der Monographie | CrossRef | empfohlen
isbn | International Standard Book Number | CrossRef | backup
isbn_print | International Standard Book Number - print version | CrossRef | nein
isbn_electronic | International Standard Book Number - electronic version | CrossRef | nein
license_ref | Lizenz, unter welcher das Buch veröffentlicht wurde | CrossRef | nein
indexed_in_crossref | zeigt an, ob das Buch bei der DOI-Agentur CrossRef registriert ist (TRUE/FALSE) | CrossRef | nein
doab | zeigt an, ob das Buch im Directory of Open Access Books indiziert ist (TRUE/FALSE) | DOAJ | nein

## Datensatz über Transformationsvereinbarungen (Transformative Agreements, TA)

* Art der Veröffentlichung: Zeitschriftenartikel
* Kostenangaben: Nein (pro Veröffentlichung in einigen Fällen optional, siehe unten)
* [CSV-Datei](https://github.com/OpenAPC/openapc-de/blob/master/data/transformative_agreements/transformative_agreements.csv) 
* [Treemap-Visualisierung (kostenbasiert)](https://treemaps.openapc.net/apcdata/ta-euro/)
* [Treemap-Visualisierung (artikelzahlenbasiert)](https://treemaps.openapc.net/apcdata/ta-count/) 

Der Datensatz Transformative Agreements (TA) enthält Metadaten zu Zeitschriftenartikeln, die im Rahmen von Transformationsverträgen und anderen Verlagsvereinbarungen veröffentlicht wurden. Diese Art von Verträgen wird mit Verlagen abgeschlossen und bezieht in der Regel größere Einrichtungen wie Forschungsorganisationen (z. B. Max-Planck-Gesellschaft) oder nationale Konsortien als Vertragspartner ein. 

Die Kosten- und Zahlungsmodelle können sehr unterschiedlich sein. Der TA-Datensatz kann sowohl Artikel mit individuell abgerechneten Kosten enthalten (z. B. Gold-OA-Artikel im Rahmen von DEAL), als auch Artikel ohne konkrete Kosteninformationen. Vertragskosten werden dabei nicht auf Artikelebene abgebildet, sondern zentral im Contracts-Datensatz erfasst. Die Verknüpfung zwischen Artikeln und Verträgen erfolgt über die group_id, die eine eindeutige Zuordnung zu den entsprechenden Vertragseinträgen ermöglicht. Gleichzeitig bleibt es weiterhin möglich, Artikel ausschließlich mit bibliographischen Metadaten, aber ohne jegliche Kostenangaben zu melden.

### Obligatorische und zusätzliche Spalten

Der TA-Datensatz besteht aus 19 Feldern und ist dem OpenAPC-Datensatz sehr ähnlich. Er enthält eine zusätzliche Spalte *Vereinbarung*, die den Namen des Vertrags angibt, unter dem der Artikel veröffentlicht wurde. Die DOI-Registrierung ist ein akzeptierter Standard für TA-Artikel, so dass die "Backup"-Regeln des OpenAPC-Datensatzes hier nicht gelten.

|Spalte	   |Beschreibung	|Quelle	| Erforderlich? |
|:--------------|:-----------------|:--------------------| :----|
institution | übergeordnete Institution, zu welcher der Autor des Artikels gehört | none | obligatorisch 
period | Jahr der Zahlung (YYYY) | none | obligatorisch
euro| Artikelkosten, die in der Regel im Nachhinein anhand einer vereinbarten Formel berechnet werden | none | nein
doi | Digital Object Identifier | none | obligatorisch
is_hybrid | zeigt an, ob der Artikel in einer hybriden Zeitschrift (TRUE) oder in einer vollständigen/Gold OA-Zeitschrift (FALSE) veröffentlicht wurde | none | obligatorisch
opt_out | Gibt an, ob es sich um einen Opt-Out-Artikel (TRUE) handelt oder nicht (FALSE) | none | obligatorisch
publisher | Name des Verlags, mit dem die TA abgeschlossen wurde | CrossRef | nein
journal_full_title | vollständiger Name der Zeitschrift, die den Artikel enthält | CrossRef | nein
issn | International Standard Serial Number | CrossRef | nein
issn_print | International Standard Serial Number - print version | CrossRef | nein
issn_electronic | International Standard Serial Number - electronic version | CrossRef | nein
issn_l | Linking International Standard Serial Number | ISSN International Centre | nein
license_ref | Lizenz, unter welcher der Artikel veröffentlicht wurde | CrossRef | nein
indexed_in_crossref | zeigt an, ob der Beitrag bei der DOI-Agentur CrossRef registriert ist (TRUE/FALSE) | CrossRef | nein
pmid | ID für Metadatensätze, die in Europe Pubmed Central (Europe PMC) indiziert sind | Europe PMC | nein
pmcid | ID für Artikel, die in der Volltextsammlung von Europe PubMed Central verfügbar sind | Europe PMC | nein
ut | Web of Science Unique Item ID | Web of Science | nein
url | URL zum Artikel, wenn kein DOI verfügbar ist | none | nein
doaj | zeigt an, ob die Zeitschrift im Directory of Open Access Journals indiziert ist (TRUE/FALSE) | DOAJ | nein
agreement | ESAC-ID (bevorzugt) oder alternativ ein sprechender Agreement-Name | none | obligatorisch
group_id | Verknüpfung mit Einträgen in der contracts.csv; besteht aus der Kombination institution_ror + esac_id (alternativ: Agreement-Name) + period | none (wird durch OpenAPC automatisch generiert) | nein

Wenn Sie zusätzliche Kosten melden wollen, können Sie entsprechende Datenfelder anhängen. Sie können dies tun, indem Sie Ihre Tabelle um eine Auswahl an Datenfelder aus dem Datensatz „Zusatzkosten“ erweitern.

## Vertragsdatensatz (contracts.csv)

* Art der Veröffentlichung: Verträge/Verlagsvereinbarungen
* Kostenangaben: Optional, kostentypbezogen
* [CSV-Datei](https://github.com/OpenAPC/openapc-de/blob/master/data/transformative_agreements/contracts.csv)

Der Vertrags-Datensatz enthält Metadaten und Kosteninformationen zu Transformationsverträgen und Verlagsvereinbarungen. Er ergänzt den TA-Datensatz, indem Vertragskosten zentral erfasst werden, während die einzelnen Artikel über die group_id mit den entsprechenden Vertragseinträgen verknüpft werden.

|Spalte	   |Beschreibung	|Quelle	| Erforderlich? |
|:--------------|:-----------------|:--------------------| :----|
| institution    | Zuordnung zum berichtenden Partner (z. B. Universität oder Konsortium) | none | ja |
| consortium| Name des Konsortiums, falls Vertrag über ein Konsortium abgeschlossen wurde | none | nein |
| contract_name | Sprechender Name des Vertrags | none | ja |
| identifier | Optionaler Vertrags-Identifier (z. B. ESAC-ID) | none | nein |
| period_from | Beginn des Lizenzzeitraums (Jahr) | none | ja |
| period_to | Ende des Lizenzzeitraums (Jahr) | none | ja |
| cost_type | Art der Kostenangabe gemäß [openCost-Vokabular](https://github.com/opencost-de/opencost/tree/main/doc) ( Publish, Read, Publish and Read, Service Fee) | none | nein |
| euro | Betrag für den jeweiligen Kostentyp | none | nein |
| group_id | Eindeutiger Schlüssel zur Verknüpfung mit Artikeln im TA-Datensatz | none (wird durch OpenAPC automatisch generiert) | ja |  

### Hinweise:

* Enthält eine Rechnung für ein Lizenzjahr mehrere Kostenkomponenten (z. B. Publish- und Read-Anteile), wird jede Komponente in einer eigenen Zeile erfasst.
* Die übrigen Felder (institution, consortium, contract_name, identifier, period_from, period_to, group_id) bleiben in diesem Fall identisch.
* Verträge ohne konkrete Kostendaten (weder auf Artikelebene noch auf Vertragsebene) können ebenfalls erfasst werden; *cost_type* und *euro* erhalten dann den Wert NA.



