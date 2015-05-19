This page is intended to present a set of metadata fields in line with linguistic best practice. It's not the same as the page at [[Metadata]] which describes specific fields in Aikuma's JSON files.

It's not clear how these should be recorded in Aikuma. By listing metadata fields here we might gain some insight into how they can be recorded and appropriately associated with files, sessions (?) and projects.

These fields have been initially taken from SayMore, an application which focuses on recording metadata for any number of files.

# Project metadata 

Title
Description
Location/Address
Region
Country
Continent
Contact person
Funding project title
Date available
Rights holder
Depositor

##Access protocol

In WaySay this specifies a pattern of access rights in accordance with existing archives. The choices are 
None, AILCA, AILLA, ANLA, ELAR, REAP, TLA or Custom.

##Description Documents

An arbitrary list of links to documents. SayMore assumes that they will be local files. URLs make more sense. SayMore also has another 'other' documents section. 

##Progress

Appear to be automatically generated based on activity statistics. Include fields such as number sessions and people. Total recording volume in primary recordings, respeaking, oral translation. 

#Sessions

This set of metadata is associated with each session in SayMore. A session can consist of a group of files of any type. In the Aikuma model this would be data associated with the primary recording.

* ID: simple name of session, used to create ID.session file. Looks like it's supposed to be small, numeric possibly.
* Title: Full text title of the session
* Date: Self explanatory
* Setting: A description of the background of the session
* People: Self explanatory
* Location: Self explanatory
* Genre: Somewhat like OLAC discourse types but it seems they have other entries like Language Play. Can create your own.
* Access: E.g. restricted to whome, male only etc. Drop down list is empty at first but will show previously selected entries.
* Situation: Unclear, large text box
* Description: Large text box. Perhaps these are akin to field notes?




