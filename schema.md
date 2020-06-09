# OpenAPC data schemas

The following schemas describe the data sets aggregated by the OpenAPC initiative. Each line conforms to a column in the according CSV file. At the moment, 3 data sets are maintained:

1. OpenAPC data set (for APCs on a per-publication basis)
2. BPC data set (for BPCs on a per-publication basis)
3. Transformative Agreements (TA) data set (for journal articles published under alternative payment models, like Springer Compact or the Wiley DEAL in Germany)

## OpenAPC data set

* Publication type: Journal articles
* Cost data: per-publication, mandatory
* [CSV file](https://github.com/OpenAPC/openapc-de/blob/master/data/apc_de.csv)
* [Treemap visualisation](https://treemaps.intact-project.org/apcdata/openapc/)

This is the original data set OpenAPC started with. It collects cost data on Article Processing Charges (APCs) on a per-publication basis. It consists of 18 metadata fields, with 5 of them being mandatory when contributing data.

### Mandatory and optional columns

Only the first 5 columns are mandatory in all cases. The 4 columns marked as optional are required **only** if at least one of the articles listed in a contributed table does not have a DOI assigned. In that case, the articles in question have to provide these 4 data fields as additional information ([Example](https://github.com/OpenAPC/openapc-de/blob/2.11.0/data/unileipzig/Transparenz2015_UL.csv)). 

|column    |description            | source | required? |
|:--------------|:-----------------|:--------------------| :----|
| institution  | Top-level organisation which covered the reported costs, e.g. "Bielefeld University" | none| mandatory |
| period  | Year of APC payment (YYYY) | none | mandatory |
| euro | The amount that was paid in EURO. Includes VAT and additional fees | none | mandatory |
| doi | Digital Object Identifier | none | mandatory |
| is_hybrid | Determines if the article has been published in a hybrid journal (TRUE) or in fully/Gold OA journal (FALSE)| none | mandatory |
| publisher | Name of the publication house that has charged the fee | CrossRef | optional |
| journal_full_title | Full name of periodical that contains the article | CrossRef | optional |
| issn | International Standard Serial Number | CrossRef | optional |
| issn_print | International Standard Serial Number - print version | CrossRef | no |
| issn_electronic | International Standard Serial Number - electronic version | CrossRef | no |
| issn_l  | Linking International Standard Serial Number | ISSN International Centre | no
| license_ref | License under which the article has been published | CrossRef | no |
| indexed_in_crossref | indicates if the contribution is registered with the DOI agency CrossRef (TRUE/FALSE)| CrossRef | no |
| pmid  | id for metadata records indexed in Europe Pubmed Central (Europe PMC) | Europe PMC | no |
| pmcid | id for articles available in Europe PubMed Central full text collection | Europe PMC | no |
| ut | Web of Science unique item id | Web of Science | no |
| url | URL to article if no DOI is available | none | optional |  
| doaj | Indicates if the journal is indexed in the Directory of Open Access Journals (TRUE/FALSE) | DOAJ | no |

## Related Work

- [JISC Collection Template (xlsx)](https://www.jisc-collections.ac.uk/Jisc-Monitor/APC-data-collection/)
- [CASRAI profile Open Access APC report](http://dictionary.casrai.org/Open_Access_APC_Report)
