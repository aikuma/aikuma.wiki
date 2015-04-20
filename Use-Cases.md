### Approval

Owner reviews each file and its metadata, and approves it for public sharing.
Owner may need to check that particular Speakers or Approvers have given their ★

Requirement: Owner can see who has given the recording a star.

### Archiving

Owner can export files for external archiving. Files are tagged, and all files with a tag are exported as a zipfile. The archived bundle may contain public files owned by others.

### Deletion

Owner can mark a file for deletion (so long as it has not yet been publicly shared). This results in the file being hidden from file listings, not actually deleted. A file may have been p2p-synced, and once the deletion flag is p2p-synced the file will no longer be visible.

### Download

Operator identifies files of interest, and queues them for download. The file and its associated metadata is downloaded next time the phone has bandwidth. This could result from query or from sharing.

### Editing metadata

Owner edits the metadata for a speaker or a file, and a new version of the metadata is created (the old one is not deleted). Updating the same metadata across multiple devices will cause the most recently changed file to be in effect. Only files owned by the Owner can be deleted.

* TBD: filename convention
* TBD: create issue for functionality, only looking at most recent metadata file

### Export

Owner can export a playlist, for the purpose of burning a CD or importing to iTunes. This creates a zipfile of audio and a contents page, in an export folder on the phone.

### Feed

Operator sees a feed of items including items on the device, and items that are the result of follows.

### Following

Owner can follow an item, a user, a language, or any other tag. New items appear in their feed. When a file is selected, it is queued for Download (see Download). 

### Import

Owner can import a source audio file and create a new item for it.

* TBD: how to support bulk import – currently requires reverse-engineering the file structure

### Informed Consent

Owner reads a click-through document, covering their own informed consent, and asserting that they will obtain informed consent from Speakers.

* TBD: ability to tag a recording as representing informed consent (could be an oral commentary on a file that says "if you agree please give your name etc"), could be informed consent of several people at once.
* TBD: each Speaker has an informed consent flag and a link to file(s) that document their informed consent

### Query

Owner searches and browses the centrally stored items, by language, location, speaker, popularity, etc. When a file is selected, it is queued for Download (see Download). 

### Tracking

Owner can see the activity of each person, over time, and recognise their contribution (e.g. maybe compensation for work during the past 24 hours).

TBD: how to get permission / control this sharing (privacy issue)

### Tag

Owner can tag any file. Owner might tag the file with a tag that the owner is currently querying (so that it now shows up in their feed; a lightweight way to assign work).

* TBD: are these tags public? (Check consensus practice on social bookmarking)

### Restore

Owner can restore the contents of their phone. If the files were corrupted, the Owner can delete them (via USB) then restore from the cloud. If the device was lost, the Owner can obtain another phone, sign in, and restore from the cloud. User settings (e.g. languages being followed) are also restored.

* TBD: files that were p2p-synced to another owner's phone could make their way back to the Owner's phone via the cloud

### View Speaker

Owner can view a Speaker's metadata. Owner sees whether they are already following that person, and can follow/un-follow, in order to see that Speaker's activity in their stream. It is a separate act to download a file (see Download).








