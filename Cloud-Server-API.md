### POST http://server/index

* Performs a search
  - calls FusionIndex.search 
* Expects urlencoded form data with search criteria
* returns
  - 200 + JSON representation of result list
  - 204 if no results found


### GET http://server/index/{identifier}

* Gets metadata for item identified by identifier in URL
  - calls FusionIndex.getItemMetadata 
* Expects no content from client
* returns
  - 200 + JSON representation of item metadata
  - 404 if item not found


### POST http://server/index/{identifier}

* Adds new metadata item, with identifier in URL
  - calls FusionIndex.index
* Expects urlencoded form data with metadata values
* returns
  - 202 if successfully added to index
  - 400 + explanation if there's an issue with the metadata fields (missing values, format errors)
  - might require another status code

### PUT http://server/index/{identifier}

* updates a metadata item, with identifier in URL
  - calls FusionIndex.update
* Expects urlencoded form data with metadata values
* returns
  - 202 if successfully added to index
  - 400 + explanation if there's an issue with the metadata fields (missing values, format errors)

### PUT http://server/file/{identifier}/share/{email}

* Share a file identified by {identifier} with an account identified by {email}
* Returns
  - 200 if the file is successfully shared
  - 404 if the file can't be shared