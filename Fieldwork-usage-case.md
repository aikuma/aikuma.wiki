This page describes a fieldworking scenario which is intended to help organise Aikuma workflow design. Topics discussed here include defining projects, events and activities. 

Changes 23/3/2015: Updated projects definition. Renamed events to folders, updated definition. Removed unnecessary definition of sessions. Fundamental rework of activities. Added 'things that tumble out' section.

### The linguist @ base camp

Linguist may refer to owner operator more generally but it's easier to talk specifically about linguistic fieldwork.

The linguist is primarily based in a township where they have accommodation and reasonable access to equipment and infrastructure. The linguist's agenda sees them ask participants to perform a range of specific tasks. We have an absolute requirement to document each speaker's consent and record relevant metadata.

The linguist has recruited a participant from a nearby village. We aim to have the participant act as an operator in the paralinguist sense, in that they will perform activities based on some training. Our participant will take a number of phones back to their village, recruit additional participants and have those participants assume the role of speakers in Aikuma. This is an off-grid scenario. 

The entire activity over the course of a weekend is considered the village event (events defined later).

The linguist has a box of cheap commodity Android smartphones. They wish to minimize the amount of work preparing these devices.

Multiple phones must be set up and installed. This can be done at base camp or out of country. Nevertheless it would probably be helpful to facilitate manual APK installation. This also ensures that the Aikuma version used for the project remains stable (imagine the horror if a Google Play update resulted in lost data).

Aikuma should be easily set up to join the existing effort. After the app is installed, we may enter a project identifier. Appropriate data is synced to each phones for off-grid use based on the project. 

Nice to have: We may also support a peer-to-peer model. Once a project is established, other phones 'see' another phone via peer-to-peer Wi-Fi, detect Aikuma via a broadcast, display available Aikuma projects and facilitate joining of the project with a simple click and entering a pin number.

### Defining: Projects

A project relates to a particular endeavor including a documentation project or an ARC-funded research project. A typical project might be "Taiwan, Bettinson, Saisiyat". A project is hopefully a long term project. A project exports curated data to archives, e.g. a collection.

A project needs to define a hashtag set. Justification: Projects define their workflow and logistics based on the circumstances specific to the project. Elsewhere in the Aikuma ecosystem, non-linguist users may adopt keywords for hashtags with different definitions than those within a linguistically-informed project.

From 23/3/2015 meeting: Some of what I aimed to do with folders is already done with Google usernames. If I sign-in with Google, this accomplishes the same thing as joining a project and entering a PIN number, say. I still think a 'project' can have members with different Google usernames, and that a project should have minimally a unique set of tags (Steven mentioned this could be under the hood something like: #secretproject_respeaking) where #secretproject_ is simply not shown via the UI). Another counter point is we don't want to get in the way of people doing stuff with Aikuma immediately. This suggests there is no absolute requirement to enter a project. 

### Defining: Items

This is a collection of material relating to a single primary recording, or other activity such as responding to images or video. For example, an item may have a narrative, a respoken narrative and a translation. Aikuma currently lists items in a flat view on the front page.

### Defining: ~~Events~~ Folders

Renamed to folders. Events is needlessly specific, and has some confusion with Android terminology. Folders organise the view of Activities and Items. This is chiefly motivated because the flat folder view is impractical with large numbers of items. 

In this usage case, folders are conceived of as relating to specific real-world events, such as a particular endeavor. In this usage case I propose that an event is the remote village documentary event that will take place over a weekend, to be managed by our recruited paralinguist. Imagine that there's a special ceremony that weekend.

The linguist has set an agenda for the event. Such as recording of a number of campfire songs, obtaining translations, and also showing a number of images of local plants and asking participants to describe them. 

The linguist instantiates a folder to represent this event. The folder is populated with a number of activities as part of the research gathering agenda.

A folder may be minimally considered:

1. A name and a description
2. One or more hashtags which identify activities or items.

When one joins a project, there should be a list of all folders. Folders are also a handy way to identify files for syncing. It is impractical to sync all items to a phone.

### Defining: Activities

An activity is a particular type of versatile data entry. It is used to //specify// work that should be done. Performing an activity results in one of two outcomes: Either an item is created, or a file is added to an existing item. These cases are described:

1. NEW recording activity: Will create a new item based on the primary recording just made.
2. All other cases: Will create files and add them to the appropriate item.

Therefore an activity contains these properties:

1. A hashtag used to tag items that result from performing the activity
2. Identify of user which is requesting the work (used for communicative/feedback purposes)
3. If type is not NEW recording, specify related Item by hashtag (important!)
4. //Optionally// instruction text or perhaps a link to an Item which suffices as an instruction
5. //Optionally// numerical targets simple intended to show how many of the files are 

Note: This changes the need to record store specific files for an activity and recycles the general functionality of items. If the activity specifies a related Item, then this Item is synced when the activity is synced. Therefore if we are setting up an elicitation activity, we need two things, the Item (with the primary data for elicitation) and the Activity.

Activities need to be able to select related items via some logic, but it isn't quite clear how. For example, an activity to add new users? What about the speaker bios and consents? These must be associated with particular recruited users, and also remain countable somehow.

## Example of Fieldwork usage case

We have unboxed a virgin phone, pushed the Aikuma APK to the phone (or more likely just downloaded it via a local web server). We have signed in each phone to Google. 

Starting up Aikuma, we sign-in to Google. We then join a project. Aikuma shows a list of Folders based upon the joined Project. We may tap on a Folder and request that it is synced.

The view within a Folder has been set up as follows:

Recruit speakers: 4 done, target = 10

Record speaker consent: 3 done, 1 remaining!

Record speaker biography: 2 done, 2 remaining!

Translate speaker biographies: 1 done, 3 remaining!

Record campfire stories: 4 done, target = 5

Translate campfire stories: 2 done, 2 remaining!

Describe edible plants: 2 done, target = 10

The purpose of this view is to demonstrate a list of activities which are expected. To provide some guidance on targets, and to highlight work which really has to be done (consent and so on).

## Things that tumble out

We need a new UI activity type for approval. This will need to:

1. Provide some instructions
2. Provide a file as the pseudo-primary file (but it might not be the primary data in an Item)
3. Provide controls to play, pause etc
4. Provide a way to signal approval, disapproval? 
5. Perhaps the user can record something by way of a comment?








