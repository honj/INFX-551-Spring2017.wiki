**What elements are necessary to meet your stakeholders' expectations?**

Based on our user stories, and using the DCAT specification as a reference, we selected a number of properties to describe for our catalog and datasets. Many or most of these were fairly standard categories. We did identify some areas that would be especially useful for our datasets:
* Information about the spatial and temporal coverage of datasets
* Information about the data collection practices, possibly in the form of unstructured metadata within a description field
* Information about the agencies responsible for data collection, using controlled vocabulary if available for agency names, etc.
* Themes/categories/keywords/etc. to give a sense of the focus of datasets

Here are specific elements from https://www.w3.org/TR/vocab-dcat that would meet their needs. While all of these are under DCAT (dcat:xxx) some are from Dublin Core (dct:xxx) or FOAF (foaf:xxx).1

_Collection level / Catalog_ (dcat:Catalog)

* dct:issued
* dcat:record
* dct:title
* dct:description
* dct:modified
* dct:language
* foaf:homepage
* dct:publisher
* dct:spatial
* dcat:themeTaxonomy
* dct:license
* dct:rights
 
_Item level / Dataset_ (dcat:Dataset)

* dct:issued
* dct:title
* dct:description
* dct:modified
* foaf:primaryTopic
* dct:language
* dct:publisher
* dct:spatial
* dct:temporal
* dcat:theme
* dcat:keyword
* dcat:landingPage
* dcat:contactPoint
* dcat:distribution
* dct:accrualPeriodicity
* dct:identifier

**Will an existing schema meet all of these requirements?**

Yes, DCAT. DCAT contains elements of nine different namespaces. This allows for some flexibility within our repository. For example, we can use the rigid parts of Dublin Core (e.g. publisher, title, license) in conjunction with FOAF’s web-friendly bits (e.g. homepage). 

**If not what extensions or modifications are needed?**

DCAT seems capable of handling sufficient metadata to describe our catalog and datasets.

**How does this align with the repository software (CKAN) that you have chosen.**

* CKAN is free. LFS entities are often small businesses with tight budgets.
* CKAN is open source. So it can be modified as needed over time as LFS trends adapt and change to new demands and trends.
* CKAN has a spatial extension that allows users “to perform spatial queries and to display the dataset extent on the frontend.”2
* CKAN API seems rather limited compared to DCAT.
* CKAN has its own metadata schema. It seems that an extension is necessary to facilitate the use of the DCAT schema with CKAN.

**What is (at most basic level) required for an application profile?**

An application profile pulls in various elements and properties from different namespaces and/or schemas to describe records and the data catalog as a whole.

**Reflection**

In order to prepare this activity write-up, individually, we all engaged with the DCAT schema with the goal of gaining a detailed understanding of how we could use it to describe our data catalog as a whole, as well as describe individual datasets. Coming together as a group, felt that we had all had the goal of gaining an understanding sufficient to use this schema in practice--to actually create encoded metadata.

Reflecting on this, and discussing our level of understanding of DCAT in real-life usage, we felt that we had come to a place where perhaps we could head in one of two directions.

First, we thought that perhaps we had been a little over-ambitious in our aim and that maybe actually using DCAT to encode metadata associated with a repository in real-life should not have been our focus. In this case, maybe we need to zoom out and approach the curation protocol in terms of generating an overview of what needs to be created, as opposed to getting in and doing the actual creation/coding/etc.

Or, we thought, if the goal is actually to utilize DCAT to describe a dataset in real-life, we felt that we would need to try to come to some kind of understanding of what knowledge we would need to gain in order to accomplish this. This route could be called the “dig in and take the time to gain requisite technical knowledge to use DCAT in the real world.”


**Notes**
1) “The name 'FOAF' is derived from traditional internet usage, an acronym for 'Friend of a Friend'.” http://xmlns.com/foaf/spec/ 
2)  https://github.com/ckan/ckanext-spatial/blob/master/README.rst 

