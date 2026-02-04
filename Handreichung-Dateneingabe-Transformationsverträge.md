## Einleitung

Der TA-Datensatz erfasst Artikel, die im Rahmen von Transformationsverträgen und Verlagsvereinbarungen veröffentlicht werden, und ermöglicht damit die systematische Verknüpfung von Publikationen mit den entsprechenden Vertragsinformationen. Historisch wurden für hybride DEAL-Verträge sogenannte Equivalent APCs (EAPCs) manuell durch die Einrichtungen berechnet, während für Artikel aus anderen Verträgen aufgrund der unterschiedlichen Zahlungsmodalitäten keine EAPCs ermittelt wurden.

Mit OpenAPC v5 (02/2026) wird die Erfassung und Verarbeitung dieser Daten deutlich flexibler: Bislang war die OpenAPC-Datensammlung vollständig artikelbasiert, d. h. Verträge konnten nur indirekt über die unter ihnen veröffentlichten Artikel dargestellt werden. Der neu eingeführte [Vertragsdatensatz](https://github.com/OpenAPC/openapc-de/wiki/schema-de#vertragsdatensatz-contractscsv) erlaubt die zentrale Erfassung von Vertragsmetadaten und Kosteninformationen auf Vertragsebene. OpenAPC orientiert sich dabei am [openCost-Schema für Verträge](https://github.com/opencost-de/opencost/tree/main/doc#data-schema-for-contractstransformative-agreements-opencostcontract). Artikel aus den jeweiligen Verträgen werden über eine *group_id*, eine eindeutige Kennung, die Artikel mit einem Vertrag verbindet, automatisch mit den entsprechenden Vertragseinträgen verknüpft.

Die Berechnung potentieller EAPCs geschieht seitdem automatisiert im Backend des [Treemaps-Servers](https://treemaps.openapc.net/), Einrichtungen müssen EAPCs somit nicht mehr selbst berechnen.

Darüber hinaus werden Gold-OA-Artikel, die Bestandteil eines Vertrags sind (z. B. DEAL), künftig nicht mehr im APC-, sondern direkt im TA-Datensatz geführt. Der APC-Datensatz enthält künftig ausschließlich Artikel, die eigenständig mit APCs bezahlt wurden und keiner vertraglichen Vereinbarung zugeordnet werden können.
Diese Neuerungen reduzieren den manuellen Aufwand für die Einrichtungen erheblich, verbessern die Konsistenz der Daten und ermöglichen eine flexiblere Darstellung von Kosten und Vertragsinformationen – insbesondere bei Verträgen mit gemischten Zahlungsmodellen oder unterschiedlichen Publikationsarten.

### Mindestanforderungen zur Datenreichung

Mit dem Wechsel zu OpenAPC v5 können Einrichtungen Artikel aus Transformationsverträgen und Verlagsvereinbarungen in einheitlicher Form melden und dabei Kostendaten sowohl auf Artikel- als auch auf Vertragsebene angeben. Dabei gilt:
    
* Die Daten müssen alle relevanten Pflichtfelder gemäß TA-Schema enthalten (siehe [TA-Datenschema](https://github.com/OpenAPC/openapc-de/wiki/schema-de#obligatorische-und-zus%C3%A4tzliche-spalten-2)).
* Die Bereitstellung erfolgt in maschinenlesbarer Form, bevorzugt als CSV-Datei per E-Mail oder über GitHub (als Pull Request).
* Kostendaten auf Artikelebeen werden wie gewohnt im Feld *euro* zeilenweise angegeben. Kostendaten auf Vertragsebene hingegen sollten formlos zusammen mit der Artikel-CSV übermittelt werden; eine separate Vertragsdatei durch die Einrichtung ist nicht erforderlich. OpenAPC übernimmt die Erstellung der benötigten Einträge im Vertragsdatensatz und ggf. die Eintragung der übermittelten Vertragskosten.
* Die Daten müssen unter einer Open-Data-Commons-Lizenz öffentlich verfügbar und nachnutzbar sein.
* Eine Kontaktperson pro Einrichtung wird empfohlen, entfällt jedoch, wenn die Einrichtung bereits regulär an OpenAPC teilnimmt.

### Datenschema und Pflichtfelder

Die Artikel im TA-Datensatz folgen weitgehend dem bekannten APC-Datenschema. Jede Variable entspricht einer Spalte, pro Artikel wird eine Zeile verwendet. Die Zuordnung der Artikel zu Verträgen erfolgt über eine Verknüpfung mit dem neuen Vertragsdatensatz ([contracts.csv](https://github.com/OpenAPC/openapc-de/blob/master/data/transformative_agreements/contracts.csv)).

Wichtige Unterschiede zum APC-Datensatz:
* Der TA-Datensatz enthält Artikel mit und ohne individuelle Kosten.
* Artikel werden über das neue Feld *group_id* mit den entsprechenden Einträgen in der contracts.csv verknüpft. 

### Erfassung und Zusammensetzung der Kosten

Die Kosteninformationen im TA-Datensatz werden auf zwei Ebenen abgebildet:

#### 1. Artikelbasierte Kosten
Artikel mit bekannten individuellen Kosten (z. B. rabattierte APCs) werden direkt im Feld *euro* erfasst. Dies betrifft insbesondere Gold-OA-Artikel aus DEAL-Verträgen oder einzelne Hybrid-Artikel mit nachweisbaren Kosten.

#### 2. Vertragsbasierte Kosten
Artikel, deren Kosten über die zugehörigen Verträge in der contracts.csv abgegolten werden, erhalten im Feld euro den Wert NA. Die contracts.csv enthält alle relevanten Metadaten und Kosteninformationen auf Vertragsebene.

Die Verknüpfung zwischen Artikeln und Verträgen erfolgt über die *group_id*, die eine eindeutige Zuordnung sicherstellt. Auf dieser Basis übernimmt das Daten-Backend des Treemap-Servers die automatisierte Berechnung von Equivalent APCs (EAPCs). In der Treemap-Visualisierung können sowohl artikelbasierte Kosten als auch die automatisch berechneten EAPCs angezeigt werden.

### Pflichtfelder

* institution — Name der Universität oder außeruniversitären Forschungseinrichtung
* period — Jahresangabe des Veröffentlichungsdatums (acceptance date)
* doi — Digital Object Identifier
* is_hybrid — Kennzeichnung, ob der Artikel in einer Hybrid- oder OA-Zeitschrift veröffentlicht wurde (TRUE/FALSE)
* agreement — Verknüpfung mit einem Vertrag im contracts.csv; entweder ESAC-ID oder sprechender Vertragsname
* opt_out — Kennzeichnung von Opt-Out-Artikeln; falls nicht vorhanden, wird beim Anreichern automatisch auf FALSE gesetzt.

### Optionale Felder
* Zusatzkosten (colour charge, page charge etc.) können angegeben werden, sofern sie artikelbasiert sind.

### Vertragsdaten (contracts.csv)

Metadaten und Kosteninformationen zu Transformationsverträgen und Verlagsvereinbarungen werden zentral im Vertragsdatensatz. Dort werden folgende Felder erfasst:
* institution — Zuordnung zum berichtenden Partner 
* contract_name — Sprechender Name des Vertrags
* identifier — optionaler Vertrags-Identifier (z. B. ESAC-ID)
* period_from / period_to — Zeitraum, auf den sich die jeweilige Kostenangabe bezieht (Lizenzjahr innerhalb eines Vertrags)
* cost_type — Art der Kostenangabe gemäß openCost-Vokabular
* euro — Betrag für den jeweiligen Kostentyp
* group_id — eindeutiger Schlüssel zur Verknüpfung von Vertrags- und Artikeldaten

Vertragskosten werden in der contracts.csv kostentypbezogen erfasst. Enthält eine Rechnung für ein Lizenz- bzw. Vertragsjahr mehrere Kostenkomponenten (z. B. Publish- und Read-Anteile), wird jede Komponente in einer eigenen Zeile abgebildet. Die Einträge unterscheiden sich dabei ausschließlich in den Feldern cost_type und euro, während die übrigen Vertragsmetadaten identisch bleiben.

### Direkte Meldung ohne separate Vertragsdatei

Bei direkter Meldung von TA-Artikeln per CSV-Datei (z. B. per E-Mail oder Pull Request) müssen Einrichtungen keine separate Vertragsdatei einreichen.
Vertragsbezogene Angaben können in diesem Fall formlos gemeinsam mit der Artikel-CSV übermittelt werden. Dazu zählen insbesondere
* die eindeutige Benennung des zugrunde liegenden Vertrags (z. B. Vertragsname und/oder ESAC-ID),
* der Zeitraum, auf den sich die Kostenangaben beziehen (Lizenzjahr), sowie
* die zugehörigen Kosten nach Kostentyp (z. B. getrennte Beträge für unterschiedliche Kostenkomponenten).

Es kann vorkommen, dass Einrichtungen Artikel aus Verträgen melden, ohne konkrete Kosteninformationen (weder auf Artikelebene noch auf Vertragsebene) bereitzustellen. Auch in diesen Fällen werden die Publikationen erfasst, sodass OpenAPC die bibliographischen Metadaten dokumentiert und die Anzahl der unter einem bestimmten Vertrag veröffentlichten Artikel erfasst werden kann. In der contracts.csv werden solche Verträge dennoch mit einem Eintrag verzeichnet; die Felder cost_type und euro enthalten in diesem Fall den Wert „NA“.