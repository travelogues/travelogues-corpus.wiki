# Documentation for Metadata to the travelogues-corpus 

**Please note**: We will update the metadata regularly. Updates will be announced. 

2020-02-21: The metadata cleanse ist still ongoing. Note that the metadata we provide is not yet the final version. 

## Introduction
This documentation is intended to provide information on (1) how we created the metadata to our corpus, (2) which dataformat and (3) controlled vocabularies we used. You find a list of used entities with detailed explanations below (4). 

## How we created the metadata 
### History - or where we started from 
We currently work on correction and enrichment of the metadata to our corpus. The basic information for our enrichment stems from the Austrian National Library's old card catalogs. From 1848 until the beginning of the 20th century an extensive handwritten card catalog was produced. Each sheet of the still existing card catalog contains information on authors, titels, place of publication and year of publication as well as the edition's format and the copies' shelfmark. In the 1960ies these sheets were transferred to typewritten standardized cards by shortening information. From this time on librarians also produced an alphabetical subject-catalog by enriching copied cards with subject-headings following a local controlled vocabulary. Later these cards were read by means of Open Character Recognition (OCR) and the extracted data ingested into the library administration system. Within this translation process some information was lost, some was distorted. In course of the [Austrian Books Online project (ABO)](https://www.onb.ac.at/digitaler-lesesaal/austrian-books-online-abo) - the library's extensive digitalization-project - a team of librarians corrected a lot of mistakes and restored a lot of lost information. Due to restricted resources in this project metadata could not be enriched as much in detail as needed for our purpose. Thus for the Travelogues-project our datalibrarian had to do much cleaning, evaluating and enriching manually. 

### Our Metadata in the library catalog
Instead of extracting metadata from the library's catalog to enrich it in a stand-alone database, we decided to use the library's administration system (ALMA - Exlibrisgroup) for initial search queries, for corpus-setup, for data-cleaning and data-enrichment. Our datalibrarian wrote a unique application profile for the aim of finding appropriate solutions for the project's needs by following the rules for library cataloging (see below: Format). 
We cecked each copy carefully and described each edition extensivel by using information given in the resource itself or in domain-specific databases and bibliografies like [VD16 ](https://www.bsb-muenchen.de/sammlungen/historische-drucke/recherche/vd-16/), [VD17 ](http://www.vd17.de/), [VD18](https://gso.gbv.de/DB=1.65/?COOKIE=U8179,K8179,D1.65,E68eef848-a,I0,B8458++++++,SY,A,H6-12,,16-17,,19-21,,30,,50,,60-62,,73-75,,77,,88-90,NOESTERR.+NATIONALBIB+WIEN,R193.171.142.43,FN) or the [Bibliografie Reiseliteratur Eutin](https://lb-eutin.kreis-oh.de/index.php?id=352). 
For individual elements and values see the list below. 

#### Metadata format
We applied **RDA** (Resource Description & Access [RDA-Toolkit ](http://access.rdatoolkit.org/)) to our metadata records by considering special amendments for the German-speaking countries (D-A-CH) as well as for Old printed books ([Sondermaterialien Alte Drucke](https://wiki.dnb.de/display/RDAINFO/AG+Alte+Drucke+%7C+RDA+und+Sondermaterialien). 

Rules applied: **RDA** | RDA-amendments D-A-CH | Amendments for old books (AG Alte Drucke) 
Language: **German**
Dataformat: **MARC21**

## How we retrieved metadata from the library
The metadata provided here has been retrieved using the [SACHA](iiif.onb.ac.at)-infrastructure . Each manifest (JSON-file) available via SACHA contains MODS-XML (Metadata Object Description Schema) and METS-XML (Metadata Encoding And Transmission Standard). iiif.onb.ac.at/mods/[barcode] and iiif.onb.ac.at/mets/[barcode]. 

## Which metadata do we provide 
The Metadata provided in the JSON-files is only an extraction of the metadata we edited. Each JSON-file contains information on title, contributors, publication place, publishers, date of publication, language, extent and selected subject headings as well as structural metadata for the original printed resource and the digital resource. 
The **barcode** is identifier for a single copy of a distinct edition as well as the copy's digital representation. 
The **AC-number** is identifier for a single metadata-record in the library's [Open Public Access Catalogue](https://search.onb.ac.at/primo-explore/search?vid=ONB&lang=de_DE) or the [Austrian Union Catalog ](http://search.obvsg.at/primo-explore/search?vid=OBV&lang=de_DE&fromRedirectFilter=true). 
For more detailed metadata you can search the  [Open Public Access Catalogue](https://search.onb.ac.at/primo-explore/search?vid=ONB&lang=de_DE) by either using the AC-number as identifier or any other relevant search-term. 
You can also retrieve metadata (MODS XML-files) via [SACHA](https://iiif.onb.ac.at/gui/manifest.html) by using the barcode as identifier, or directly by adding an individual barcode at the end of: https://iiif.onb.ac.at/mods/ [e.g. https://iiif.onb.ac.at/mods/Z185142104] 

List of elements (labels) and values with explanations: 

label | value | explanation
------- | ----- | -----------
Contributor | Contributors with GND-ID as attribute | List of contributors to the manifestation (RDA) including publishers and printers. Controlled vocabulary: GND. 
Title | Title statement | Full title. For volumes of multi-volume-editions with count and separate title for each volume. 
Place | Publication place | Publication place as it appears in the resource. 
Publisher | Publisher statement | Publisher's or printer's statement as it appears in the resource.
Date Issued | Year of publication | Exact dates in four digits (aaaa). Estimated dates in square brackets [aaaa]. 
Extent | Extent of the printed resource | Number of pages and/ or leaves. Controlled vocabulary: RDA. 
Subject Heading | Subject Headings | List of subject headings with GND-ID as attributes, separated by comma. 
Location | Shelfmark | Shelfmark of the original printed book available in the collection of the Austrian National Library. 
Disseminator | Name of provider | Default: Austrian Books Online. 
Language | Language of the manifestation | Default: German. 
Barcode | Barcode as identifier for the digital resource | Note that one resource (manifestation) can have more than one barcode. The barcode is the identifier for each individual copy. 
IDNR | AC-number as identifier for the metadata record | AC-number is the identifier for metadata records in the Austrian Union Catalogue (OBVSG). You can also run a query in the [Open Public Access Catalogue](https://search.onb.ac.at/primo-explore/search?vid=ONB&lang=de_DE) by means of this identifier. 
Scan Date | Scan date | Date of scan of resource by Google-Books: year-month-dayTtimestamp. 
Process Date | Process date | Date of processing by Google-Books (Setting of bounding boxes, preadjustement for OCR-reading and OCR-Reading): year-month-dayTtimestamp. 
Copyright Expires as of | Declaration of copyright | Date of expiration of copyright as set by Google-Books for the use of the digital resources: year-month-dayTtimestamp. 








 
 

