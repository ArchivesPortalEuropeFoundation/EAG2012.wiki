# Major revision of EAG2012
The Working Group on Standards (WGoS) at Archives Portal Europe Foundation has initiated the major revision of [EAG2012](https://github.com/ArchivesPortalEuropeFoundation/EAG2012), the Encoded Archival Guide to capture structured data on institutions with archival holdings. While all current issues being discussed in the context of this revision can be found in a [list view](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/issues) here on GitHub, this current page means to provide a more general overview and some orientation with regard to:
* different sections of EAG2012;
* groups of elements of the same type, e.g. all elements for encoding names or all elements for encoding identifiers;
* specific types of intended changes, e.g. with regard to including references or links to other resources;
* etc.

## Timeline
An initial call for comments was shared with deadline of 27 March 2020, though the WGoS continues taking in comments and feedback from the community. We would want to encourage feedback and comments being sent via [GitHub](https://github.com/ArchivesPortalEuropeFoundation/EAG2012) as a central place to collect, review and follow up on potential future changes. Alternatively, you can address the WGoS via email (standards@archivesportaleurope.net) and we will then include your feedback and comments on GitHub accordingly.

Following up on
* the [major revision of EAC-CPF](https://github.com/SAA-SDT/eac-cpf-schema/issues), the Encoded Archival Context - Corporate Bodies, Person, and Families, conducted by the Technical Subcommittee on Encoded Archival Standards; 
* the expected consultation of the most recent drafts of the Records in Contexts [Conceptual Model](https://www.ica.org/en/egad-ric-conceptual-model) and [Ontology](https://www.ica.org/en/records-in-contexts-ontology);
the revision of EAG2012 will kick off during the second half of 2020, aiming at the publication of an initial draft within a year's time from then.

## Additional context
EAG2012 goes along with the International Standard for Describing Institutions with Archival Holdings ([ISDIAH](https://www.ica.org/en/isdiah-international-standard-describing-institutions-archival-holdings)) published by the International Council on Archives. In addition to the (technical) schema in [XSD](http://www.archivesportaleurope.net/Portal/profiles/eag_2012.xsd) as well as [RNC and RNG](http://wiki.archivesportaleurope.net/images/4/4b/EAG_2012_rnc_and_rng_files.zip) formats, there is a [Tag Library](http://www.archivesportaleuropefoundation.eu/images/docs/EAG2012_TagLibrary.html) available online with descriptions, examples of use and examples of encoding for all current EAG2012 elements. 

## Current issues
GitHub includes a [list view](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/issues) of all current issues. In addition, this current page presents various options to group these issues for ease of access.

### Grouped by EAG2012 sections and ISDIAH areas
By EAG2012 section <br/>(see [Tag Library](http://www.archivesportaleuropefoundation.eu/images/docs/EAG2012_TagLibrary.html) for details) | By [ISDIAH](https://www.ica.org/en/isdiah-international-standard-describing-institutions-archival-holdings) area |
----- | ----- | 
[`<control>` and its subelements](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/%3Ccontrol%3E%20and%20subelements) <br/>These are elements that contain information concerning the EAG XML file itself and its maintenance. | [Control area](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/ISDIAH%20Control%20area) <br/>This includes a unique identification of the description of the institution with archival holdings and information on how, when and by which agency the description was created and maintained  |
[`<identity>` and its subelements](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/%3Cidentity%3E%20and%20subelements) <br/>These are elements to identify the institution with archival holdings (identifiers, names, types). | [Identity area](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/ISDIAH%20Identity%20area) <br/>This area includes information which uniquely identifies the institution with archival holdings and which defines standardised access points |
[`<desc>` and its subelements](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/%3Cdesc%3E%20and%20subelements) <br/>These are elements to describe the institution with archival holdings and its services (contact details, history, holdings, etc.) | [Contact area](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/ISDIAH%20Contact%20area) <br/>This includes information on how to contact the institution with archival holdings <br/>[Description area](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/ISDIAH%20Description%20area) <br/>This includes  information about the history, current structure and collecting policies of the institution with archival holdings <br/>[Access area](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/ISDIAH%20Access%20area) <br/>This includes information about how to access the institution with archival holdings: public opening hours, any restrictions to access, etc. <br/>[Services area](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/ISDIAH%20Services%20area) <br/>This includes information about the technical services offered by the institution with archival holdings |
[`<relations>` and its subelements](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/%3Crelations%3E%20and%20subelements) <br/>These are elements that put the institution with archival holdings in relation to other institutions and other resources. | n/a |

### Grouped by type of element or change
* [Elements with formatting options](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/Elements%20with%20formatting)
* [Name elements](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/Name%20elements)
* [Identifier elements](https://github.com/ArchivesPortalEuropeFoundation/EAG2012/labels/Identifier%20elements)