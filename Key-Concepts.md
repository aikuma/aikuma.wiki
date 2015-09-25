### Ownership

* files belong to the Owner that they were created by (could be an Operator using someone else's phone)

### Items

* an item is a source recording and its associated metadata, plus any spoken annotations (respeakings, translations, aka derivative files)
* an item is identified using an arbitrary, globally unique 12-letter lowercase string
* an item contains files owned by one or more Owners
* if an item has not yet been shared, it can only have files owned by a single Owner
* NEW: items are the unit for searching and downloading
* NEW: files (audio+tags) are the unit of sharing

### Storage

* each device has its own local storage
* each Owner has their own private Google Drive (where devices are synced)
* publicly shared files live on a central Google Drive and can be accessed from Aikuma and the Web

### Sharing

* public sharing = centrally archived: only the owner of a file can publicly share it
* external sharing = share a link to the publicly shared item: anyone can do this so long as it is already publicly shared
* private sharing = share the file via private cloud sharing: anyone can privately share any file on their device

### Projects

* a project can be implemented via a shared account (all phones signed in to a special project account) or just by having the phones owned by the same Owner
* all files are p2p-synced across all phones, facilitating sharing of phones between Operators
* project work may happen off-grid, so we use p2p-sync
* the decision to follow a language or person is shared (so if one Operator does a follow, all Operators share this follow; this is because following involves downloads to the device and we treat the set of devices as one)
* tasks are managed using tags

### Consent

* informed consent is app-wide (not per file)
* click-through agreement for Owner
* speakers optionally associated with an informed-consent recording

### Privacy

* all files are private until publicly shared
* however files can be p2p-synced, but this is only for the purpose of cloud sync (preservation in case of catastrophic loss)
* owner can only see activity on the phones they own
* anyone can see files that have been shared (count them, inspect their duration)

### Modes
* administrator mode - allows viewing of deleted files, other special functionality
* owner mode - default mode, allows full functionality
* operator mode - owner can put into this mode, only allows specified functionality, app cannot be quit

### Data
* for any data file on a phone, there is always corresponding metadata (so we can provide information to users, and so we know whether the file belongs to the current user, etc)
* some data might exist in multiple versions: audio original, video original plus extracted audio, 15 second audio sample

### Audio Annotations
* a _commentary_ is any kind of spoken annotation of a source, optionally anchored to an offset; it is usually sparse, and not time-filling like a translation
  * e.g. a listener wants to suggest a better way to phrase something, or make a factual correction
* a _respeaking_ is a careful phrase-by-phrase repeat of the original source, in the same language; the source is slowed down by default
* an _interpretation_ is a sentence-by-sentence spontaneous translation into another language (usually a widely spoken language)
