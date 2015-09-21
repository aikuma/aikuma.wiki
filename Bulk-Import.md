## Pre-conditions

- The csv file needs to have a list of recording metadata and be at the same level of the recording files
- The recordings are assumed to be source files
- Speakers of the recording should be imported before the bulk-import of recordings
- Examples:
```
recordings/
    speakerlist.csv
    recordinglist.csv
    sourceA.wav
    sourceB.wav
    sourceC.wav 
    ...
```

## The recording csv file format
- title : description, title of the source recording
- filename : The source recording file's name without extension (extension is assumed to be '.wav')
- imagename(optional) : The source recording-image file's name without extension (extension is assumed to be '.jpg')
- date : Creation date  (Format is assumed to be 'YYYY-MM-DD')
- speakers : a comma separated list of speaker names
- comments : free text
- languages : a comma separated list of language-codes
- Examples:

![image](https://cloud.githubusercontent.com/assets/7444407/9173067/f735c6c6-3fba-11e5-9f0e-c55e20783dd8.png)


## The speaker csv file format
- speaker : A name of each speaker


## Recording bulk-import steps
1. Put the source wave files and a recording csv file, containing a list of source metadata, in the same folder
2. Open an Aikuma-app and Select the menu item 'import'
3. Select 'Recording'
4. If the recording csv file is selected, all of the recording will be imported
5. If there is any parse error, toast will pop up with a feedback message
