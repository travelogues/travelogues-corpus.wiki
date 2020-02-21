# Documentation for Metadata in travelogues-corpus 

**Please note**: Metadata will be updated regularly. Updates will be announced. 

2020-02-21: current metadata has not been uploaded yet. Metadata provided at that time is still an older version that stems from the old card catalogue. 

## Introduction
This documentation is intended to provide information on (1) how the metadata for the travelogues-corpus has been edited, (2) which dataformat and (3) controlled vocabularies were used. A list of used entities with detailed explanations is added as well (4). 

## How metadata has been edited
### History 
The metadata provided originally stems from the Austrian National Library's old card catalogues. From 1848 until the beginning of the 20th century an extensive handwritten card catalogue was produced. Each sheet contained information on authors, titels, place of publication and year of publication as well as the edition's format and the copy's shelfmark. In the 1960ies those sheets were transferred to typewritten standardized cards by shortening information. For the alphabetical subject-catalogue cards were enriched with subject-headings following a local controlled vocabulary. Later these cards were OCR-ed and the extracted data ingested into the library administration system. Many mistakes were corrected and much lost information restored in the course of the Austrian-Books-Online project (ABO). Due to restricted resources metadata could not be enriched substantially in the ABO-project. For the Travelogues-project much of cleaning, evaluating and enriching metadata had to be done manually. 

### Travelogues-metadata in the library catalogue
Instead of extracting metadata from the library's catalogue to transform it in a stand-alone database, we decided to use the library's administration system (ALMA - Exlibrisgroup) for initial search queries, for corpus-setup, for data-cleaning and data-enrichment. Therefore a unique application-profile has been developed, finding appropriate solutions for the project's needs by following the rules valid in the OBV (Österreichischer Bibliothekenverbund). 
Each copy was carefully cecked and each edition extensively described by using information given in the resource itself or in domain-specific databases and bibliografies like [VD16 ](https://www.bsb-muenchen.de/sammlungen/historische-drucke/recherche/vd-16/), [VD17 ](http://www.vd17.de/), [VD18](https://gso.gbv.de/DB=1.65/?COOKIE=U8179,K8179,D1.65,E68eef848-a,I0,B8458++++++,SY,A,H6-12,,16-17,,19-21,,30,,50,,60-62,,73-75,,77,,88-90,NOESTERR.+NATIONALBIB+WIEN,R193.171.142.43,FN) or the [Bibliografie Reiseliteratur Eutin](https://lb-eutin.kreis-oh.de/index.php?id=352). 
For individual elements and values see the list below. 

#### Format
We applied **RDA** (Resource Description & Access [RDA-Toolkit ](http://access.rdatoolkit.org/)) by considering special amendments for the German-speaking countries (D-A-CH) as well as for Old books ([Sondermaterialien Alte Drucke](https://wiki.dnb.de/display/RDAINFO/AG+Alte+Drucke+%7C+RDA+und+Sondermaterialien). 

Rules applied: **RDA** | RDA-amendments D-A-CH | Amendments for Old books (AG Alte Drucke) 
Language: **German**
Dataformat: **MARC21**

## How metadata has been retrieved
The metadata provided here has been retrieved using the SACHA-infrastructure [SACHA](iiif.onb.ac.at). Each manifest (JSON-file) available via SACHA contains MODS-XML (Metadata Object Description Schema) and METS-XML (Metadata Encoding And Transmission Standard). iiif.onb.ac.at/mods/[barcode] and iiif.onb.ac.at/mets/[barcode]. 

## Which metadata is provided 
The Metadata provided in the JSON-files is only an extraction of the metadata edited. Each JSON-file contains information on title, contributors, publication place, publishers, date of publication, language, extent and selected subject headings as well as structural metadata for the original printed resource and the digital resource. 
The **barcode** is identifier for a single copy of a distinct edition as well as the copy's digital representation. 
The **AC-number** is identifier for a single metadata-record in the library's Open Public Access Catalogue or the Austrian Union Catalogue. 
For more detailed metadata you can search the [Open Public Access Catalogue](https://search.onb.ac.at/primo-explore/search?vid=ONB&lang=de_DE) by either using the AC-number as identifier or any other relevant search-term. 
You can also retrieve metadata (MODS XML-files) via [SACHA](https://iiif.onb.ac.at/gui/manifest.html) by using the barcode as identifier, or directly by adding an individual barcode at the end of: https://iiif.onb.ac.at/mods/ [e.g. https://iiif.onb.ac.at/mods/Z185142104] 

List of elements / values: 

label | value | explanation
------- | ----- | -----------
Contributor | contributors with GND-ID as attribute | List of contributors to the manifestation (RDA) including publishers and printers. Controlled vocabulary: GND. 
Title | title statement | Full title. For volumes of multi-volume-editions with count and separate title for each volume. 
Place | publication place |
Publisher | publisher statement | publisher or printer statement as it appears in the resource.
Date Issued | year of publication | exact dates with four digits (aaaa). Estimated dates are within brackets [aaaa]. 
Extent | extent of the printed resource | number of pages and/ or leaves. Controlled vocabulary: RDA. 
Subject Heading | list of subject headings with GND-ID as attributes, separated by comma. 
Location | shelfmark | shelfmark of the original printed book available in the collection of the Austrian National Library. 
Disseminator | provided by | default: Austrian Books Online. 
Language | language of the manifestation | default is German. 
Barcode | barcode as identifier for the digital resource | Note that one resource (manifestation) can have more than one barcode. The barcode is the identifier for each individual copy. 
IDNR | AC-number as identifier for the metadata record | AC-number is the identifier for metadata records in the Austrian Union Catalogue (OBVSG). You can also run a query in the [Open Public Access Catalogue](https://search.onb.ac.at/primo-explore/search?vid=ONB&lang=de_DE) by means of this identifier. 
Scan Date | scan date | date when resource was scanned by Google-Books: year-month-dayTtimestamp. 
Process Date | process date | daten when processed by Google-Books (OCR-Reading): year-month-dayTtimestamp. 
Copyright Expires as of | declaration of copyright | date when copyright as set by Google-Books for the use of the digital resources will expire: year-month-dayTtimestamp. 








 
 

