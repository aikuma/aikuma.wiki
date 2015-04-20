_This page is defunct because proper archiving functionality is outside the scope of Aikuma; collections can be managed via a shared account._

## Collections

Every Owner has their own private collection, and all files they create or download are part of that collection. An Owner can create one or more public collections. These public collections are the unit for archiving. The process of approving a file for archiving is to add it to a public collection.

* an Owner can add any available file to a their own collection, i.e. they can add files they have created, or files they have downloaded from other collections
* a file can exist in multiple collections
* a collection is a possible unit for downloading
* once an item is added to a collection it cannot be removed (making something public cannot be undone)

## Metadata

A collection is associated with OLAC Metadata as follows:

| Element           | Contents                                                                  |
| ------------------|---------------------------------------------------------------------------|
| identifier        | `userid_collection_name`                                                  |
| title             | supplied when the collection is created                                   |
| contributor       | the Owner, plus all included Speakers, and all Owners of its files        |
| subject.language  | the language(s) of the source files in the collection                     |
| language          | the language(s) of the translation and commentary files in the collection |
| date              | the year or year-range of the collection                                  |
| description       | `FIXED TEXT`                                                              |
| format            | `code="audio/???"` hh:mm:ss, n.nMB, nn files, 1 channel, 16kHz, 16 bits   |
| publisher         | `FIXED TEXT`                                                              |
| type.discourse    | the discourse types of the source files                                   |
| type.linguistic   | `primary_text`                                                            |

Except for identifier and title, this information can be automatically populated.
When the collection is updated, the metadata needs to be updated.

## Issues

* no deletion really?
* file storage for collections (same as tagging?)
