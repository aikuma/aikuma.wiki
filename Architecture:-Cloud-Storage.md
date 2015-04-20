### API Structure

```
,--------------------------------------.
|         Applications                 |
`--------------------------------------'
,--------------------------------------.
|     Aikuma Cloud Storage API         |
`--------------------------------------'
,----------------. ,--------. ,--------.
| Aikuma Web API | | Fusion | | Google |
`----------------' | Tables | | Drive  |
,------------------'  API   | | API    |
|                           | |        |
`---------------------------' `--------'
```

### Interactions between Phones and Google Drives

A phone stores collected data to its own Google Drive, which is public.

```
Phone  ----store--->  Google Drive (personal, public)

Phone  ----store--->  Google Drive (personal, public)

           .....

Phone  ----store--->  Google Drive (personal, public)
```

A phone fetches data from its own Google Drive as well as other public Google Drives.
The public Google Drives are indexed by a single instance of Fusion Tables.

```
Phone  <---load-----  Google Drive (personal)
        \
         |`---------  Google Drive (public)
         |    ...            ...
          `---------  Google Drive (public)
```

### Overview

Data is collected on Phone1 using the Aikuma app. Aikuma app uses Aikuma Cloud Storage
API to store and index the data.

Phone2 uses Aikuma Cloud Storage API to search the Fusion Tables index and downloads
data from individual Google Drives.

```
Phone1  -----metadata--->    Server     ------index------>  Fusion Tables
        \               (Aikuma Web API)                      (FT API)
         |                                                        |
          `-----data-----> Google Drive                           |
                               |                                  |
                              /                                  /
          .--<----data-------'                                  /
         /                                                     /
Phone2  ----<--------<-------GD index------<-------<----------'
```