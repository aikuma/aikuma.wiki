SayMore is a Windows only application which is fairly popular among field linguists for handling a collection of audio and video files, organising metadata and presenting a workflow process for linguistic fieldwork.

It's desirable to support export from Aikuma into SayMore for those who are using Aikuma within a linguistic fieldwork setting. First we must understand the SayMore data structure and workflow.

## Basic behavior

SayMore places it's files within a SayMore folder created in the user's Documents folder.Within SayMore there are folders which correspond to SayMore projects. Any project changes are automatically saved. Open/create opens a dialog which shows previous projects. It also offers the ability to browse for a project in another location. I presume having done that, SayMore changes will update the files in the chosen location.

The basic structure and format is simple. SayMore copies any kind of file associated with a session (add file) into the folder. If the file is playable media then a metadata XML file is created and an ELAN-format XML file. This file contains segmentation information and the transcripts. To work on video files, SayMore will first extract a wav from the video. 

SayMore relies heavily on human readable file names that represent meaningful metadata. This reflects current practice in linguistic fieldwork (Nick T speaks about appropriate file names in field methods courses, PARADISEC standards define meaningful filenames and so on). This extends towards the workflow management depending on particular aspects of file names. 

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

Note that _Photo and _Source have been added to files that have been copied and renamed or automatically generated. 

## File structure with respeaking

In SayMore one can load up any audio file (and it nicely extracts audio from MP4 video files too) and segment the audio in a number of ways. I used the careful speech tool to do this on a test video. This resulted in:

```
Test/
    Sessions/
        1/
            1.session
            VIDfile_Source.mp4
            VIDfile_Source.mp4.meta
            VIDfile_Source_StandardAudio.wav
            VIDfile_Source_StandardAudio.wav.meta
            VIDfile_Source_StandardAudio.wav.annotations.eaf
            VIDfile_Source_StandardAudio.wav.oralAnnotations.wav
            VIDfile_Source_StandardAudio.wav.oralAnnotations.wav.meta
        VIDfile_Source_StandardAudio.wav_Annotations/
        0_to_2.5_Careful.wav
        2.5_to_4.3_Careful.wav
        4.3_to_6.7_Careful.wav
        6.7_to_9.1_Careful.wav
        9.1_to_11.4_Careful.wav
        11.4_to_13.9_Careful.wav
        13.9_to_15.957_Careful.wav
        
```
## Discussion

By implementing a basic SayMore export, we'll also have implemented a minimal way to get data into ELAN. ELAN's XML format is more involved but it's not particularly difficult. Segments are first specified in TIME_SLOT with id handles, annotations are given elsewhere with the same id handles. 

