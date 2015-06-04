## Recording-Metadata filename format

- (Recording filename) + "-metadata.json"
- Created for recordings
- Examples:
`kxwkyliqzkek-hjkh365@gmail.com-source-metadata.json`, 
`pkaruynyggdl-testrnrmf@gmail.com-respeak-191869-metadata.json`

## Recording Metadata structure (JSON: Key:Value pairs)

- format : vnd.wave / mp4 (String)
- location : \[latitude, longitude\] (2-length JSON array of floating-point numbers)
- android_id : Android ID (String)
- speakers : \[speakerA-ID, speakerB-ID, ...\] –– **TO BE DELETED**
- date : Creation date  (String)
- suffix : "" / 6-digit respeaking-number (String)
- file_type : source / respeak / interpret (String)
- version : v01 / v02 / ... (String)
- samplerate : 16000 (Integer)
- languages : \[languageA-code, languageB-code, ...\] –– **TO BE DELETED**
- source : null / (version)-(item ID)-(user account)-source (String)
- bits_per_sample : 16 (Integer)
- item_id : item ID (String)
- name : description, title of the source recording / "" (String)
- comments : free text (String) (optional)
- device : (Manufacturer name)-(Model name) (String)
- num_channels : 1 (Integer)
- user_id : User ID (String)
- duration_msec : Recording duration in msec (Integer)
- Examples:

`{"format":"vnd.wave", "location":[-37.80116496,144.98398879], "android_id":"bc6e547795b44430", "speakers":["SLKZGNBJOBGW"], "date":"2015-03-20T13:16:17Z", "suffix":"", "file_type":"source", "version":"v01", "samplerate":16000, "languages":["ara","eng"], "source":null, "bits_per_sample":16, "item_id":"kxwkyliqzkek", "name":"lan", "device":"LGE-NEXUS 5", "num_channels":1, "user_id":"hjkh365@gmail.com", "duration_msec":884}`, 

`{"format":"vnd.wave", "location":[-37.80116496,144.98398879], "android_id":"bc6e547795b44430", "speakers":["XRTILAONHJLB"], "date":"2015-02-28T03:36:59Z", "suffix":"191869", "file_type":"respeaking", "version":"v01", "samplerate":16000, "languages":["eng"], "source":"v01-pkaruynyggdl-testrnrmf@gmail.com-source", "bits_per_sample":16, "item_id":"pkaruynyggdl", "name":"", "device":"LGE-NEXUS 5", "num_channels":1, "user_id":"testrnrmf@gmail.com", "duration_msec":11593}`

## Speaker-Metadata filename format

- (Speaker ID) + "-metadata.json"
- Created for speakers
- Examples:
`OUGRGYNVNFES-metadata.json`

## Speaker-Metadata structure (JSON: Key:Value pairs)

- id : Speaker ID (String)
- languages : \[languageA-code, languageB-code, ...\] –– **TO BE DELETED**
- date : Creation date  (String)
- user_id : User ID (String)
- version : v01 / v02 / ... (String)
- name : name of the speaker (String)
- comments : free text (String) (optional)
- Examples:

`{"id":"OUGRGYNVNFES","languages":["eng","fra","hin"],"user_id":"testrnrmf@gmail.com","version":"v02","name":"John Smith"}`