## Metadata filename format

- (Recording name) + "-metadata.json"
- Created for recordings
- Examples:
`kxwkyliqzkek-hjkh365@gmail.com-source-metadata.json`, 
`pkaruynyggdl-testrnrmf@gmail.com-respeaking-191869-metadata.json`

## Metadata structure (JSON: Key:Value pairs)

- Format : vnd.wave / mp4 (String)
- location : \[latitude, longitude\] (2-length JSON array of floating-point numbers)
- androidID : Android ID (String)
- speakers : \[speakerA-ID, speakerB-ID, ...\] (JSON array of speakers' IDs)
- date : Creation date  (String)
- suffix : "" / 6-digit respeaking-number (String)
- file_type : source / respeaking (String)
- version : v01 / v02 / ... (String)
- sampleRate : 16000 (Integer)
- languages : \[languageA-code, languageB-code, ...\] (JSON array of language codes)
- source : null / (version)-(item ID)-(user account)-source (String)
- BitsPerSample : 16 (Integer)
- item_id : item ID (String)
- name : description of the file (String)
- device : (Manufacturer name)-(Model name) (String)
- NumChannels : 1 (Integer)
- user_id : User ID (String)
- durationMsec : Recording duration in msec (Integer)
- Examples:

`{"Format":"vnd.wave", "location":[-37.80116496,144.98398879], "androidID":"bc6e547795b44430", "speakers":["SLKZGNBJOBGW"], "date":"2015-03-20T13:16:17Z", "suffix":"", "file_type":"source", "version":"v01", "sampleRate":16000, "languages":["ara","eng"], "source":null, "BitsPerSample":16, "item_id":"kxwkyliqzkek", "name":"lan", "device":"LGE-NEXUS 5", "NumChannels":1, "user_id":"hjkh365@gmail.com", "durationMsec":884}`, 

`{"Format":"vnd.wave", "location":[-37.80116496,144.98398879], "androidID":"bc6e547795b44430", "speakers":["XRTILAONHJLB"], "date":"2015-02-28T03:36:59Z", "suffix":"191869", "file_type":"respeaking", "version":"v01", "sampleRate":16000, "languages":["eng"], "source":"v01-pkaruynyggdl-testrnrmf@gmail.com-source", "BitsPerSample":16, "item_id":"pkaruynyggdl", "name":"", "device":"LGE-NEXUS 5", "NumChannels":1, "user_id":"testrnrmf@gmail.com", "durationMsec":11593}`