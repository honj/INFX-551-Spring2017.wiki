# Deposit Policy
## Self-deposit vs. submission
The Local Food Systems (LFS) repository exists somewhere on the continuum between a self-deposit repository and a submission repository. While we allow self-submission, in order to be published, all datasets must include specified core metadata elements. We also ask for viable contact information for the purpose of providing feedback regarding data quality and improving the usability and quality of future data submissions.
## Collection policy/acceptable scope
We accept data related to local food systems. Examples include data related to urban agriculture, farmers markets, food deserts, community gardens, on-farm sales, and community-supported agriculture. 
## Submission requirements for data depositors
* The author/owner of content deposited in the LFS repository must be willing and able to grant the LFS repository the right to preserve and distribute the work via the repository. (Taken from [Cornell eCommons Content Collection Policy](http://guides.library.cornell.edu/ecommons/contentpolicy) > Ownership/Intellectual Property.)
* In order for data to be published, submission of metadata is required for each dataset, which must include specified core metadata elements. These include:
  * Title
  * Date issued
  * Description
  * Publisher
  * Spatial coverage
  * Temporal coverage
  * Contact point
* See [Application Profile](https://github.com/honj/INFX-551-Spring2017/wiki/27-April-2017-AWU:-Application-Profile) > Item level / Dataset (dcat:Dataset) for a full list of recommended dataset-level metadata elements.
* Viable contact-person information must be submitted with each dataset, at minimum email address and organizational affiliation. 
## Accepted formats
While there are no limitations on acceptable file formats, non-proprietary formats are highly encouraged. For a list of recommended file formats for a variety of data types, see [Cornell eCommons Recommended File Formats](http://guides.library.cornell.edu/ecommons/formats) > File formats for digital content: Probability for full long-term preservation (table). 
Datasets and/or other materials submitted in formats in the “Low” or “Medium” columns in the table above may not be published in the repository. 
## Deposit size limits
Individual datasets may not exceed 100 MB.
## Preservation support by format
The LFS repository’s ability to provide assurance of digital preservation will vary depending on file format. Find below details regarding categories of preservation support for different file format categories. 
Content below is taken from the [IllinoisWiki Digital Preservation Support Policy](https://wiki.illinois.edu/wiki/display/IDEALS/Digital+Preservation+Support+Policy). For convenience, the file formats in Category 1, 2, and 3 below may be thought of as corresponding roughly to the High, Medium, and Low columns, respectively, in the [Cornell eCommons Recommended File Formats](http://guides.library.cornell.edu/ecommons/formats) > File formats for digital content: Probability for full long-term preservation table.
### Category 1 - Highest Confidence - Full Support
#### Description:
Most confidence in ability to provide long term preservation to content and functionality
Highest level of preservation support in effort to maintain viability, renderability, and understandability as well as functionality of original digital object.
#### Criteria:
* Is in a format this is publicly documented (example: xml);
* Is in a format this is widely adopted (example: xhtml);
* Is in a format that may be rendered by multiple software packages (example: txt);
* Is in a format that has lossless data compression (example: uncompressed tiff files); and
* Contains no embedded files or dynamic content (example: txt).
#### Actions:
* Monitor file format for changes that might warrant transformation or reassessment;
* Migration of document to successive format when necessary;
* Basic preservation including:
  * bitstream maintenance;
  * persistent, permanent identifier;
  * preservation metadata;
  * onsite and offsite backup copies;
  * regular virus and file corruption checks;
  * periodic refreshments to new storage media.
#### Examples:
* Plain text document in unicode
* A tiff image
### Category 2 - Moderate Confidence - Intermediate Support 
#### Description:
Moderate confidence level in ability to provide long term preservation to content of file
Intermediate level of preservation support in effort to maintain maintain viability, renderability, and understandability (but not functionality) of original digital object.
#### Criteria:
* Is in a format that is publicly documented;
  * AND is in a format that has lossy data compression (example: Ogg Vorbis);
  * OR is in a version of a format that has been deprecated in favor of a later version (example: HTML 3.0).
OR
* Is in a proprietary format;
* Is in a format that is widely adopted; and
* Is in a format that is of enough public and/or commercial interest that tools are likely to be available to migrate them to successor formats.

**NOTE:** Files with embedded content (for example, a PowerPoint (ppt) with a AVI video file (avi) inserted into it) are more preservable if the files are deposited as separate files within the same item. If the content remains embedded, it will likely not remain intact when the file is transformed to a more preservable format.

**NOTE:** Files with dynamic content (for example, an Excel spreadsheet (xls) with dynamic functions - even simple ones!) are more preservable if the dynamic content is either documented (for example, a note in an Excel spreadsheet explaining the functions that are included) or the document is saved as a static document (for example, a cell in an Excel spreadsheet that is the sum of a column is saved as the sum, not the function of adding the multiple cells).
#### Actions:
* Monitor file format for changes that might warrant transformation or reassessment;
* When possible, transformation to a format that preserves the content and when possible the formatting and style of the original, but not necessarily the functionality.
* Basic preservation of original object including:
  * bitstream maintenance;
  * persistent, permanent identifier;
  * preservation metadata;
  * onsite and offsite backup copies;
  * regular virus and file corruption checks;
  * periodic refreshments to new storage media.
#### Examples:
* Microsoft Word document (proprietary format)
* A compressed TIFF file.
### Category 3 - Low Confidence - Basic Preservation Only 
#### Description:
Low confidence level in ability to provide long term preservation to content of file
Basic level of preservation support in effort to maintain maintain viability of original digital object only.
#### Criteria:
* Is in a proprietary format;
* Is in a format about which little information is publicly available;
* Is in a format that is not widely adopted;
* Is in a format with lossy data compression;
* Is supported by a single or very few software platforms; and/or
* Is in a format that does not meet the criteria for any of Categories 1-2.
#### Actions:
* Basic preservation of original object only including:
  * bitstream maintenance;
  * persistent, permanent identifier;
  * preservation metadata;
  * onsite and offsite backup copies;
  * regular virus and file corruption checks;
  * periodic refreshments to new storage media.
#### Examples:
* Kodak Photo CD format (pcd)
* Windows Media Video (wmv)
## Weeding policy
Decisions regarding items to be removed from the collection will be guided primarily by applicability of the following statements.
* The item has not been accessed
* The item is in a format enabling only a low level of preservation support
* The item lacks significant, direct relation to local food systems
Data depositors will be contacted after a weeding decision has been made and will be given 90 days to appeal. Data providers are responsible for keeping their contact information up to date.
## Reflection on the activity
Determining some aspects of this deposit policy felt somewhat arbitrary. For example, the imposition of a maximum size on deposits at 100 MB seemed somewhat hypothetical, as the biggest dataset we’ve encountered so far in our collection scope is 2 MB. Detailing specific digital preservation actions also seemed somewhat arbitrary given our lack of actual physical infrastructure. In this case, we adopted a best-practices scenario that seemed realistic based on what we imagined a “standard” data storage infrastructure might look like. 

