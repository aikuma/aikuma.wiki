### Documentation projects

* there may be a cluster of phones being used in a documentation project (maybe off-grid)
 * all files are synchronised across all phones, facilitating sharing of phones between Operators
 * any of the phones can be switched to administrator mode (requires the Owner's authentication)
 * the decision to approve a file for archiving is pushed to all phones
 * the decision to follow a language or person is shared (so if one Operator does a follow, all Operators share this follow; this is because following involves downloads to the device and we treat the set of devices as one)

### Modes
* administrator mode - becomes the hub, managing other phones?
 * must allow for loss of any individual phone, so no phone can be "special"
* user mode - minimal functionality
* lockdown mode - phone is locked to a small number of tasks, can't quit app easily?

### Data
* for any data file on a phone, there is always corresponding metadata (so we can provide information to users, and so we know whether the file belongs to the current user, etc)
* some data might exist in multiple versions: audio original, video original plus extracted audio, 15 second audio sample

### Audio Annotations
* a _commentary_ is any kind of spoken annotation of a source, optionally anchored to an offset; it is usually sparse, and not time-filling like a translation
  * e.g. a listener wants to suggest a better way to phrase something, or make a factual correction
* a _respeaking_ is a careful phrase-by-phrase repeat of the original source, in the same language; the source is slowed down by default
* an _interpretation_ is a sentence-by-sentence spontaneous translation into another language (usually a widely spoken language)

