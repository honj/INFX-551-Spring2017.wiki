## Group discussion
The team members got together and began reviewing the details of two repository software platforms: Dataverse and CKAN. A number of side-discussions regarding GitHub functionality and markdown language also took place.  
The point of this activity was to decide on a repository software platform to utilize in conjunction with our curation protocol, which will be the main project for the quarter. Group members were a little unsure of exactly what role a repository platform will play in our protocol. However, we set forth to identify some main characteristics of these two platforms, and based on what we knew about the data we had already collected and would likely collect, attempted to discern the best fit for our project.
## Repository software analysis
### Platform-Name CKAN
+ Language of codebase: Python and JavaScript
+ Current Release: Unsure
+ Current release under use: Unsure
+ API availability: JSON API
+ Type of Data accepted: Lots, including CSV (spreadsheet imports), PDF, TXT, JPEG, and direct input
#### Metadata features:
Title, unique identifier, groups, description, data preview, revision history, license, tags, multiple formats (if provided), API key
#### Major Strengths:
Used for civic data similar to ours ("official data portals by national and local governments")  
Accepts file types common in our data  
Supports visualizations and geospatial data  
Full-text search  
Fuzzy matching  
Extra fields  
RSS feeds  
Revision history
#### Major weaknesses:
Julia thinks that it looks too much like Facebook
#### Potential path to implementation:
...
### Platform-Name: Dataverse
+ Language of codebase: Python, R, JavaScript
+ Current Release: 4.6.1
+ Current release under use: 4.6.1
+ API availability: SWORD API
+ Type of Data accepted: “Upload any type of quantitative or qualitative data (in any format)”
#### Metadata features:
"[D]escription/citation, domain-specific or custom fields, file metadata"
#### Major Strengths:
Sounds good for published articles  
Integrated with other systems  
Accepts “any” format  
Geospatial mapping  
Good citation support
#### Major weaknesses:
...
#### Potential path to implementation:
...
## Repository software: Decision
The group as a whole is interested in using CKAN. We have gleaned some basic information from a review of the product websites, such as the fact that the kinds of datasets we may collect can be accomodated by CKAN, for example. However, as a result of our lack of extensive software development or other specialized knowledge, our interest in CKAN is based to a significant extent on the fact that the website detailing the features of this software seems to us more accessible. CKAN also seems to be more frequently employed for government and civic data (similar to our project's data), while Dataverse is geared toward research data.