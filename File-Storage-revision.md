There are multiple issues with Aikuma's local file storage at present, here's a non-exhaustive list:

* Metadata are non-prettified json, this is difficult to read by humans and is not linguistic best practice (XML)
* Root index.json has redundant -Source for each entry
* Strange folder structure /a/ai/aikuma.test@gmail.com/idxxxx ... is set up for a very large number of aikuma accounts, this is never going to be the case on the local device, but rather it's more likely to be the case on the number of files. Is this a cloud storage structure making it's way to local devices?
* There is no general index of files within an item, you have to scan the directory
* Mapping file is a different format, a text file
* List of languages is a different format, a csv file
* Very long filenames with redundant data such as the google account, but no way to associate folders with names of items, or names of people

Why do we care? Well, because at the moment things like "-respeaking" look imminently redundant given the addition of per-source commentary and so on. At the moment this must be scanned from filenames. I suggest we need one metadata format that may optionally contain mapping data if the file being described is of a respeaking type. We can then simply expand upon this XML format later rather than having to come up with different file name schemes.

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
```

The structure is pleasant to navigate raw. Ditch some redundant filename stuff like the account and instead insert something that makes it easier for a human to find something. All metadata can simply be opened in a text editor. Anything acting on the data does not need to resort to directory scans to find files. 
