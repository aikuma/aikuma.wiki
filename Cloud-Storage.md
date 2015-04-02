## Stage 1

* cloud storage only uses individual private google drives
* background process to backup files to private drives
* no web API, sharing uses private drives (temporary measure)
* background process to call index server
* if a user gets a new android device, the backed-up files are restored to it

## Stage 2

* add central storage
* command-line tool to report stats
* host servers using Google cloud platform (https://cloud.google.com/products/compute-engine)
* index server: puts metadata into central fusion tables
* processing server: copies "archived" files from private drives to central storage
  * an item page with a predictable URL that allows anyone to see the files associated with an original recording
  * a user page with a predictable URL that shows the items associated with a given user
  * supports an API that allows external services to access centrally stored data

## Stage 3

* SoundCloud integration:
  * push archived audio with metadata
  * can time-aligned transcripts be stored as "captions"?
  * Steven to get advice from SoundCloud
* Internet Archive backup:
  * Request an Aikuma collection, aikuma user
  * push a bundle of files
  * update a bundle with a new file (e.g. for a new translation)
* Transcriber integration:
  * Authentication (using Google authentication)
    * may create a new Owner in the system; collect metadata (anyone who can create a shareable file must satisfy the requirements for an Owner)
  * Save to cloud storage

## (Stage 4)

* capture statistics from 3rd party sites and get back to phone
