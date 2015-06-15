There are some issues with Aikuma's local file storage:

Update: This has been paired back to take account of v2 and some discussion. Added social folder. None of these issues are serious.

* Metadata are non-prettified json, this is difficult to read by humans and is not established practice in common linguistic software (XML) 
* There is no general index of files within an item, you have to scan the directory
* Mapping file is a different format, a text file
* The social folder is based on zero-length files where the tag is a component of the filename 
* Very long filenames with redundant data such as the google account, with no way for a human to associate folders with names of items, or names of people

In essence we have a curious mix of using the FS as a database (particularly the social directory) and Aikuma variables in a Json file. 

I suggest we need one metadata format that may optionally contain mapping data if the file being described is of a respeaking type. We can then simply expand upon this XML format later rather than having to come up with different file name schemes. Particularly since the current filename scheme is quite space inefficient with a good deal of redundant data.

## Preliminary proposal

```
aikuma/
    languages.xml
    index.xml (contains list of accounts, and list of items)
    v02/
        user.google.com/ (replace @, risky to use in filenames)
            itemindex.xml
            speakerindex.xml
            items/
                humanreadablebit-uniqueid/
                    index.xml (not just source files but all of the respeaking files too, and mapping info also goes in here)
                    humanreadablebit-uniqueid-S.xml (previously -source.metadata)
                    humanreadablebit-uniqueid-C.xml (meant to mean commentary)
                    humanreadablebit-uniqueid-R.xml (meant to mean respeak or translation, this has mapping data inside)
            speakers/
                actualname-uniqueid/
                    actualname-uniqueid.xml (we know it's metadata)
            social/
                humanreadablebit-uniqueid/
                    metadata.xml (or .json)
```

The structure is pleasant to navigate raw. Ditch some redundant filename stuff like the account and instead insert something that makes it easier for a human to find something. All metadata can simply be opened in a text editor. Anything acting on the data does not need to resort to directory scans to find files. 


