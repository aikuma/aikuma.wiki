### Motivation

In the context of linguistic fieldwork we must not only gather oral recordings, respeaking and translation but we must also make this material accessible with rich metadata records. We should also recruit participants to perform written transcriptions where possible, although this activity doesn't have to be limited to fieldwork sites.

In the global scheme of things we imagine being able to do transcriptions on mobile devices and on web-sites in the cloud where we can recruit speakers more widely. However these features remain down the road. For now, Aikuma-powered linguistic fieldwork will need to use other tools to facilitate organising of materials, maintaining metadata and facilitating transcriptions. Additionally, it's desirable to adopt tools that provide a way to manage project workflow.

### Choice of SayMore

ELAN is the defacto standard in transcription tools. It is, however, a dauntingly complicated peice of software. It's the only choice if a word-level transcription is required. It does have simple wizards for common transcription tasks but generally it will require constant hand-holding by a field linguist. It also does not tackle organising materials and managing workflow.

SayMore is much tightly focused on a narrow set of functionality that includes organising materials, particularly describing 'sessions' with detailed metadata. It has a very easy to use interface for phrase-level transcriptions. It's fairly lightweight so can be easily installed on new PCs to recruit new participants. It also has a simple mechanisms to help organise workflow.

Neither of these software packages facilitate morpheme glossing. This is not discussed here.

### SayMore limitations & workaround

Importing Aikuma data into SayMore is feasible. However SayMore transcriptions use a single segmentation. In Aikuma, a user performing respeaking will choose their own segmentation. Likewise when they do translation, this will result in a fresh segmentation.

If we use a single annotation view for one source file, we must choose between the segmentation for respeaking or the segmentation for translation.

There are three possibilities:

1. Source transcription: We adopt respeaking segmentation. In SayMore the participant can switch between the original and careful speech version, focusing on transcribing 'what was said'
2. Translation transcription: We adopt the translation segmentation. In SayMore the participant can choose between the oral translation and optionally the original audio, focusing on transcribing (and possibly checking) the translation
3. Source & Translation transcription: We adopt the translation segmentation. We ignore careful speech audio. The participant may listen to the source and the translation and can transcribe both the source and translation

### Workflow proposal

1. We handle translation quality inside Aikuma using the oral functionality that's already there.
2. We perform a dedicated source transcription (option 1), with careful speech when available (see note)
3. We perform a dedicated translation transcription (option 2)

This is justified to make best use of Aikuma scalability (our laptop is not bottle neck in the process of quality control of translations). People who can transcribe the source language concentrate on this task rather than transcribing the more widely-spoken language. 

This also avoids rapidly switching between languages and input methods (Latin and Chinese for example). A transcription of the translation can be undertaken by people who are easier to find. For example: it's easy and cheap to find people to crowdsource online transcription of English or Chinese translations etc.

We can then _merge_ the two transcriptions into a single ELAN .eaf file with tiers that have their own segmentation. 

Note: Native speakers are unlikely to need careful speech at all. It's more likely that careful speech will be helpful to a field linguist who is still developing a phonological inventory and so on. They will probably want to import the careful speech into something like Praat or ELAN.



