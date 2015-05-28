SayMore is a Windows only application which is fairly popular among field linguists for handling a collection of audio and video files, organising metadata and presenting a workflow process for linguistic fieldwork.

It's desirable to support export from Aikuma into SayMore for those who are using Aikuma within a linguistic fieldwork setting. First we must understand the SayMore data structure and workflow.

## Basic behavior

Saymore places it's files within a SayMore folder created in the user's Documents folder.Within SayMore there are folders which correspond to SayMore projects. Any project changes are automatically saved. Open/create opens a dialog which shows previous projects. It also offers the ability to browse for a project in another location. I presume having done that that SayMore changes will update this other location.

## Basic file structure

The basic structure of a SayMore file store is as follows:

```
SayMore/
    ProjectTitle/
        People/
            NameofPerson/
                NameOfPerson.person (XML file)
                NameOfPerson_Photo.jpg (automatic copy/rename)
                ...
                ... any files
                ...
        Sessions/
            SessionTitle/
                SessionTitle.session (XML file)
                AnyFile.wav
                AnyFile_Source.wav.meta  (XML file)
                AnyFile_Source.wav.annotations.eaf (ELAN XML file)
                ...
                ... any files
                ...
        ProjectTitle.sprj  (XML file)
```

Preliminary conclusions: This basic structure and format is child's play. SayMore basically just copies any kind of file associated with a session into the folder. If the file is playable media then a metadata XML file is created and an ELAN-format XML file. This file contains segmentation information and the transcripts.

So in a nutshell, by implementing a basic SayMore export, we'll also have implemented a minimal way to get data into ELAN. ELAN's XML format is more involved but it's not particularly difficult. Segments are first specified in TIME_SLOT with id handles, annotations are given elsewhere with the same id handles. 

## File structure with respeaking



## Discussion

It would also seem to be a perfectly reasonable candidate for having Aikuma just export an entire SayMore project folder, much as that doesn't really appeal to me. I don't think merging with an existing SayMore project being worked on is a big issue. In fact... there are a bunch of helpful workflow flags in SayMore that could potentially be associated with Aikuma workflow flags.










Part 2, the specifics of interleaved oral commentary. This is more involved. 

In SayMore one can load up any audio file (and it nicely extracts audio from MP4 video files too) and segment the audio in a number of ways. I used the careful speech tool to do this on a test video. This resulted in:
