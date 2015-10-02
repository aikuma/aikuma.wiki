The storage format evolved in https://github.com/langtech/aikuma/issues/129. This page contains the official definition.

## Upper Level

This consists of a storage version, then the user id (email address associated with a google account, normalised to lowercase). To avoid large directories we embed the user id in two levels of directories, using the first two characters of the email address:

```
aikuma/
    v03/
        testrnrmf@gmail.com/
           items/
           social/      <--- may need to move?
           speakers/
        admin/                  <--- proposed
            testsnrmf@gmail_com/
                private_share/
                    ualwfcixlzpuzxcv-testieoda@gmail.com-interpret-839273-testslfle@gmail_com
                deletion/
                    alwfcixlzpuzxcv-testrnrmf@gmail.com-comment-829120-deleted.json
            testrnrmf@gmail.com/
                items/
                    ualwfcixlzpuzxcv/
                        ualwfcixlzpuzxcv-testrnrmf@gmail.com-comment-829120-deleted.json
            testslfle@gmail_com/
                items/
                    ualwfcixlzpuzxcv/
                        ualwfcixlzpuzxcv-testieoda@gmail.com-interpret-839273-deleted.json
```

## Lower Level

Issue: length of item id (can we use a longer hash of the metadata?)

Issue: globally unique filenames so that pathnames are just a convenient organization but can be dispensed with for certain uses (e.g. a linguist pulls all files for an item into a single directory)

NEW: item_id is now 16 characters long
```
testrnrmf@gmail_com/
    items/
        ualwfcixlzpuzxcv/
            ualwfcixlzpu-testrnrmf@gmail.com-source.wav
            ualwfcixlzpu-testrnrmf@gmail.com-source.jpg
            ualwfcixlzpu-testrnrmf@gmail.com-source-preview.wav
            ualwfcixlzpu-testrnrmf@gmail.com-source-metadata.json
            ualwfcixlzpu-testrnrmf@gmail.com-source-deleted.json
            ualwfcixlzpu-testrnrmf@gmail.com-source-archived.json
            ualwfcixlzpu-testrnrmf@gmail.com-comment-829120.wav
            ualwfcixlzpu-testrnrmf@gmail.com-comment-829120-mapping.json
            ualwfcixlzpu-testrnrmf@gmail.com-comment-829120-metadata.json
    social/
        ualwfcixlzpu/  <--- proposed
            ualwfcixlzpu-testrnrmf@gmail.com-source-custom-creation_story
            ualwfcixlzpu-testrnrmf@gmail.com-source-language-iso639_kor
            ualwfcixlzpu-testrnrmf@gmail.com-source-language-mycustomlanguage
            ualwfcixlzpu-testrnrmf@gmail.com-source-olac-discourse_narrative
            ualwfcixlzpu-testrnrmf@gmail.com-source-speaker-JSLFOEPSOVKW
            ualwfcixlzpu-testieoda@gmail.com-interpret-839273-custom-i_like_this
            ualwfcixlzpu-testieoda@gmail.com-interpret-839273-custom-i_like_this-deleted
            ualwfcixlzpu-testrnrmf@gmail.com-source-like
            ualwfcixlzpu-testrnrmf@gmail.com-source-dislike
            ualwfcixlzpu-testrnrmf@gmail.com-source-flag
    speakers/
        JSLFOEPSOVKW.json  <--- proposed
        JFKLEPELWXAE.json  <--- proposed
testslfle@gmail_com
    items/
        ualwfcixlzpu/
            ualwfcixlzpu-testslfle@gmail.com.transcript.txt
            ualwfcixlzpu-testslfle@gmail.com-transcript-metadata.json
            ualwfcixlzpu-testslfle@gmail.com-respeak-829120.wav
            ualwfcixlzpu-testslfle@gmail.com-respeak-829120-mapping.json
            ualwfcixlzpu-testslfle@gmail.com-respeak-829120-metadata.json
    social/
        ualwfcixlzpu/
            ualwfcixlzpu-testrnrmf@gmail.com-source-like
            ualwfcixlzpu-testieoda@gmail.com-interpret-839273-report
testieoda@gmail_com
    items/
        ualwfcixlzpu/
            ualwfcixlzpu-testieoda@gmail.com-transcript.txt
            ualwfcixlzpu-testieoda@gmail.com-transcript-metadata.json
            ualwfcixlzpu-testieoda@gmail.com-interpret-839273.wav
            ualwfcixlzpu-testieoda@gmail.com-interpret-839273-mapping.json
            ualwfcixlzpu-testieoda@gmail.com-interpret-839273-metadata.json
```

Preview wav files are the first 15-seconds of the source recording.

## Notes

* app needs to store mapping from a user_id to the speaker_id for that user
* any indexing must take account of the fact that user_ids are not case sensitive
* files in the social directory are empty

## Issues

* what if the same speaker is shared between more than one user?
    * how can we discover that a speaker already exists? but on another phone
    * how can we access the metadata for an existing speaker when it was entered on another phone?
    * Maybe the duplication of speakers between different owners is not a serious problem (in field location we will have multiple devices with the same user_id)
    * Maybe we can export the speakers from one user_id for use by another user_id?
* we need a profile page for each speaker (but how to deal with the case when a speaker exists across two user_ids)