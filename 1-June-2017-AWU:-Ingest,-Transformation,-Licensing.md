## Ingest

**How will users upload data to your repository? What kind of authenticity checks would you perform to make sure this data is what it purports to be? Does this include any virus scanning tools?**

Similar to a dropbox system, data will be uploadable via a deposit form. The form itself will be the access point to upload information. Data will not upload without filling out the required metadata and accepting the repository’s Terms of Service. Once uploaded, there are a variety of authentication extensions available via CKAN. Of the over 200 extensions, surely one or two will work for our repository.

**How will you provide a receipt to users? What kind of information should this receipt include?**

Users will receive an automated email to the address they provided in the deposit form. The email will include all of the metadata they included in the form, a pdf copy of the repository’s Terms of Service, and a brief “Thank you for using the Local Food Systems Repository, your information will be processed in the order it was received. Please email us at contactus@lfs.org with any questions/comments/concerns” sort of statement.

**How will you identify confidential/private information contained in this data? What is your policy for removing/redacting/protecting this kind of content?**

The deposit form should include a place to identify if confidential/private information is included in the datasets. Regardless, all datasets should be scanned for potential confidental/private information before granted access to the public. To remove content, a dataset may be flagged by a user as “May contain confidential or private information.” At which time, the flagged content will be automatically removed from public access and we, as curators, will be notified to review the content.

**How will you apply an identifier to each data collection? What kind? Why?**

Each dataset will have a unique, in-house identifier. This will be included in the metadata. As our repository does not primarily aim to house academic datasets, a DOI, while useful, is likely an unnecessary processing step and expense. An in-house identifier will allow us to control the formatting to include information best suited for our uses.

**What additional metadata (beyond what the depositor provides) should be created?**

The depositor will have already included the following:
* Title
* Date issued
* Description
* Publisher
* Spatial coverage
* Temporal coverage
* Email Address

Curators will also add:
* Publication Date
* Last Updated Date
* LFS Identifier

**Is there any additional documentation required to use this data?**

Users of the repository will be required to make an account with us. While we will require little more than a username and an email address, users will need to agree to our Terms of Service before given access to the data.

## Transformation

**What steps should be taken to normalize the data?**

Our normalization process includes the following steps:
* Trim leading/trailing/consecutive whitespace.
* Create consistent variable names for common fields like “address,” “location,” vegetable names, unless there is an existing codebook using the current variable names.
* Standardize missing values as a blank cell.
* Label values as number, date, or boolean (rare) as needed.
* Standardize numbers to no more than two decimal points unless there is a compelling reason to have more. 
* Standardize place names according to Geonames database if possible.
* Repair text processing errors - e.g. errors in processing special characters/accent marks.
* Facet columns with a limited number of observed values for consistency of values (capitalization, spelling, articles, etc.).
* When possible, each cell should hold only one value. For example, a location should include the address or the lat/long coordinates, not both. A new variable should be added to house additional values, and these cells should be split. This may not be feasible with our level of technical knowledge and/or for very large datasets.

**What format should the data be stored as? Does this differ from how it should be served to end-users?**
Data will be stored and served as a CSV file. Geographic data may also be provided as a KML file if there is user need.

**How will you record, store, and provide end-users information about what changes you've made to a dataset?**
Our metadata will include a last_updated field to show the date the latest version was created, as this provides the user with more information than a version number that does not indicate recency. Dataset history will be tracked internally, and if there are major changes made to a dataset (e.g. major errors corrected), a description will be provided to users. Dataset change history will be tracked by the repository.

## Licenses

**What licenses will you attach to a dataset, and why? Will you make any exceptions?**

Since our data sources are diverse, we will follow the following policy:
* For data that is ingested from another repository, the original license - or lack thereof - will be retained.
* For user-provided data that does not have a license, the [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license will be attached by default unless a user requests otherwise. This is a fairly conservative choice that still allows for re-use, but not commercial use. As our repository aims for use and re-use of data, we encourage users to apply licenses that open the data to the greatest degree possible.
* Our terms of service and deposit form will inform users of their choices regarding licenses.


## Discussion

Many of the design decisions for this activity seemed relatively straightforward, and we quickly came to an agreement on most of them. A few areas with lingering questions:
* Since our data comes from diverse sources, this means that there are caveats in a number of our processes. For example, we would want to retain codebooks for datasets that have them, which precludes certain kinds of data normalization. In general, we err on the side of preserving more information.
* We realized that this activity expanded our required metadata fields, and so we will want to revisit our metadata schema to ensure it makes sense with the policies in this write-up.
* None of us are very familiar with Creative Commons licenses. While we would like to make our data as open as possible for re-use, we imagine many users might hesitate to provide their data to be used for commercial purposes. The choice of the CC 4.0 license was based on the default license application on datasets from the Falling Fruit data collection, which one of our team members is familiar with. However, we would need to investigate licensing options more carefully.
