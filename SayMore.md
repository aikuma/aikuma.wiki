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

In SayMore one can load up any audio file (and it nicely extracts audio from MP4 video files too) and segment the audio in a number of ways. I used the careful speech tool to do this on a test video called VIDfile in a session id of '1': This resulted in:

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

The way SayMore handles oral annotations is a little eccentric and appears ot be influenced by the original BOLD specification. When using the careful speech tool, the recorded audio from the respeaker microphone is recorded into a series of mono .wav files in a folder with meaningful time-based filenames. However  VIDfile_Source_StandardAudio.wav.oralAnnotations.wav, in this example, is a stereo audio file with the original speech in the left channel and respoken speech in the right channel, non-overlapping. 

Within SayMore the files are presented in a nested arrangement. Clicking on the OralAnnotations file offers the view pictured below. When the audio is played from the preview window it is mono, switching between source and respeaking. Presumably it is doing this from the VIDfile_Source_StandardAudio.wav.oralAnnotations.wav file by switching left/right channels rather than seeking within the other files (why else create this file?).

![](http://www.plothatching.com/uni/saymoreannotations.png)

## SayMore oral annotations

SayMore automatically creates a new wav file out of three audio sources; the main source, the careful speech file and the translation file. This is an oddball three-channel wav. At this point it may not be necessary to create this file in a SayMore export since SayMore creates it as soon as the user accesses the source.wav.oralAnnotations.wav file (it's created with zero length after using one of the segmentation tools).

SayMore also creates a folder as shown in the above structure, where a number of wav files are made, corresponding to one file per segment. These files probably do need to be created. 

## ELAN format

Implementing a basic SayMore export also involves exporting to an ELAN format. ELAN's XML format is more involved but at a basic level it's not difficult. Segments are first specified in TIME_SLOT with id handles, annotations are given elsewhere with the same id handles. 

ELAN can be enormously complicated in this regard but it's very easy to represent exactly what Aikuma has recorded, e.g. any number of annotations on any number of time aligned tiers. 

SayMore has implemented a limited subset with two tiers, one time aligned transcription and one reference transcription referencing the segments of the transcription. There are some eccentricities in the SayMore implementation, see below. (The pympi module will not work and needs to be modified)

## Main points

* No impediment to a basic export of Aikuma data into SayMore's format.
* Some wav data processing required to create SayMore's intermediary files, such as individual wavs for segments and the intermediary stereo wav
* SayMore uses the presence of particular files to update an automatic workflow indicator, but this can also be done manually. I suggest manual will be best for now.

## Limitations

* SayMore's uses a single segmentation. Careful speech and respeaking must use the same segmentation.
* Eccentric way of storing derived files (respeaking, annotation). They must be chopped up into wav files for each segment and it's very fussy about the filenames, e.g. 0_to_2.15_Careful.wav
* Segmentation boundaries are rounded to 50ms
* Sensitive to the order of annotations in Elan EAF files, e.g. ignores time alignment values
* SayMore does not provide front and centre fields for languages, e.g. of translations and so on. Can probably be specified in custom fields.







