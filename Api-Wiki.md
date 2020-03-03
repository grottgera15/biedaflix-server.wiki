

# Table of Contens #

1. [Login](#login)
1. [Streaming Source](#Streaming-Source)
1. [Series](#Series)
1. [Torrent Status](#Torrent-Status)
1. [Episodes](#Episodes)

# General Information #
- All api endpoints require [authentication](#authentication) except for /login and /register

# Authentication #

Biedaflix uses JWT based authentication

## Register ##

**Path**
```
POST /register
```

**content-type=application/json**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`email`                        | string  | email used to access biedaflix
`password`                        | string  | Password used to access biedaflix

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | user was created
400 Bad Request                 | all other cases

---

## Login ##

**Path**
```
POST /login
```
**content-type=application/json**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`email`                        | string  | email used to access biedaflix
`password`                        | string  | Password used to access biedaflix


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                     | succes
401 Unauthorized                 | authorization failed

Upon succesful authorization this endpoint will return http-only cookie

# Streaming Source #

This set of endpoints is responsible for handling origins of series, like Netflix or Disney+

**Path**
```
POST /streamingSources
```

**content-type=multipart/form-data**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`name`                        | string  | streaming service name
`logo`                        | multipartFile  | streaming service logo

**Example request (with only necesarry headers)**
```bash
curl --request POST \
  --url http://api.biedaflix.pl/streamingSource \
  --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0LmVtYWlsQGdtYWlsLmNvbSIsImlhdCI6MTU4MDY5MDczMCwiZXhwIjoxNTgwODYzNTMwfQ.pTFaaGWlv1ItF0d-cZLF9dmnw1eN9f3HKJkYJvhfVcQ' \
  --header 'content-type: multipart/form-data;\
  --form name=netflix \
  --form logo=@/home/boladar/Downloads/Netflix_N_logo.png
```

**Response**


HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | streaming source was created
400 Bad Request                 | all other cases

the response is an updated object

Property    | Type    | Description
------------|---------|------------
`id`        | string | ID of the service
`name`   | string  | Name of the message
`path` | URL | url to image

```json
{
        "id": "5e3770e86c5d61571b3dff8a",
        "name": "netflix",
        "path": "http://api.biedaflix.pl/files/StreamingServiceSource/netflix.png"
}
```

---

**Path**
```
PATCH /streamingSources
```

**content-type=multipart/form-data**

Parameter           | Required             | Type    | Description
--------------------|-------------|---------|------------
`name`              | false         | string  | streaming service name
`logo`              | false         | multipartFile  | streaming service logo


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | streaming source was created
400 Bad Request                 | all other cases

the response is an updated object

Property    | Type    | Description
------------|---------|------------
`id`        | string | ID of the service
`name`   | string  | Name of the message
`path` | URL | url to image

```json
{
        "id": "5e3770e86c5d61571b3dff8a",
        "name": "netflix",
        "path": "http://api.biedaflix.pl/files/StreamingServiceSource/netflix.png"
}
```


---

**Path**
```
GET /streamingSource
```

**Parameters**

None

**Response**


HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 Ok                     | all cases

The response is a JSON Array with all available streaming services/

Each element of the array has the fololowing properties:

Property    | Type    | Description
------------|---------|------------
`id`        | string | ID of the service
`name`   | string  | Name of the message
`path` | URL | url to image

**Example**


```json
[
    {
        "id": "5e3770e86c5d61571b3dff8a",
        "name": "netflix",
        "path": "http://api.biedaflix.pl/files/StreamingServiceSource/netflix.png"
    },
    {
        "id": "5e3772ec6c5d61571b3dff8b",
        "name": "disnenyxD",
        "path": "http://api.biedaflix.pl/files/StreamingServiceSource/disnenyxD.png"
    }
]
```

# Series #

**Path**
```
POST /series
```
**content-type=multipart/form-data**

Parameter           | Required             | Type    | Description
--------------------|-------------|---------|------------
`name`              |    yes          | string  | series name
`description`       |    yes          | string  | series description
`sourceId`          |    yes          | string  | [Streaming Source](#Streaming-Source) ID
`onGoing`           |    yes          | boolean | is it currently aired
`banner`            |    no          | multipartFile | series banner
`logo`              |    no          | multipartFile | series logo


**Example request (with only necesarry headers)**
```bash

curl --request POST \
  --url http://localhost/api/series \
  --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0LmVtYWlsQGdtYWlsLmNvbSIsImlhdCI6MTU4MDY5Mjg3NywiZXhwIjoxNTgwODY1Njc3fQ.LbotoWuzGqgKDmtQXDAEflSuSXKZ7szUbFpP5D9H9Ng' \
  --header 'Content-Type: multipart/form-data; 
  --form 'name=House Of Cards' \
  --form 'description=this is a description' \
  --form sourceId=5e3770e86c5d61571b3dff8a \
  --form onGoing=false \
  --form banner=@/home/boladar/Downloads/Netflix_N_logo.png \
  --form logo=@/home/boladar/Downloads/Netflix_N_logo.png

```

**Response**


HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 Ok                     | successfully created series
400 Bad Request            | all other cases

---

**Path**
```
GET /series
```

**Parameters**

None

**Response**


HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 Ok                     | all cases

The response is a JSON Array with all available Series

Each element of the array has the fololowing properties:

Property    | Type    | Description
------------|---------|------------
`id`        | string | ID of the series
`name`   | string  | Name of the episode
`description` | string | Episode description
`banner` | object | object containing path to banner resource
`logo` |object | object containing path to logo resource
`sourceId` | string | [Streaming Source ID](#Streaming-Source)
`onGoing` | boolean | is the series currently beeing aired
`seasons` | HashMap | hash map containing current seasons, each season is a list of EpisodeLightResponse object, which is described in the table below

**EpisodeLightResponse object**


Property    | Type    | Description
------------|---------|------------
`id`        | string | ID of the episode
`name`   | string  | episode name
`available` |boolean | is episode currently available for streaming
`releaseDate` | Date | release date of the episode

**Example**


```json
[
    {
        "id": "5e38199ad95a2856f0f94e0b",
        "name": "Lord Of The Rings",
        "description": "this is a description",
        "banner": {
            "path": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/banner.png"
        },
        "logo": {
            "path": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/logo.png"
        },
        "sourceId": "5e3770e86c5d61571b3dff8a",
        "onGoing": true,
        "seasons": {
            "1": [
                {
                    "id": "5e3838a391bf9a0926a5d28f",
                    "episodeNumber": 1,
                    "name": "TURBO episode NAME",
                    "available": true,
                    "releaseDate": "2018-05-05T00:00:00.000+0000"
                },
                {
                    "id": "5e38324f91bf9a0926a5d28d",
                    "episodeNumber": 2,
                    "name": "test episode NAME",
                    "available": true,
                    "releaseDate": "2018-05-05T00:00:00.000+0000"
                }
            ]
        }
    }
]
```

# Episodes #

**Path**
```
POST /episode
```
**Parameters**

**content-type=application/json**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`seriesId`                        | string  | [Series](#Series) id
`seasonNumber`                    | int     | season number
`episodeNumber`                   | int     | episode number
`name`                            | string  | episode name / title
`releaseDate`                     | date    | releaseDate
`magnetLink`                      | string  | magnet link to corresponding torrent


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 Ok                     | successfully created episode
400 Bad Request            | all other cases

---

**Path**
```
GET /episode?id
```
**Parameters**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`id`                        | string  | id of wanted episode, you can get it by calling [Series](#Series)

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 Ok                     | succes
400 Bad Request            | episode of given id does not exist

The response is a JSON objec with following properties

Property    | Type    | Description
------------|---------|------------
`id`        | string | ID of the episode
`episodeNumber` | int | episode number
`name`   | string  | episode name
`available` |boolean | is episode currently available for streaming
`releaseDate` | Date | release date of the episode
`videoSources` | HashMap | hash map containing links to video assets associated with given quality [1080,720,480]
`subtitles` | HashMap | hash map containing links to subtitle assets associated with given language ["PL","ENG"]
`thumbs` | Array | array of objects containing path to thumb assets

**Example**

list of thumbs is usually really long, but in this example it's cut for readability.

```json
{
    "id": "5e3838a391bf9a0926a5d28f",
    "episodeNumber": 1,
    "name": "TURBO episode NAME",
    "available": true,
    "releaseDate": "2018-05-05T00:00:00.000+0000",
    "videoSources": {
        "1080": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/s1/e1/1080.mp4",
        "720": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/s1/e1/720.mp4",
        "480": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/s1/e1/480.mp4"
    },
    "subtitles": {
        "PL": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/s1/e1/subPL.json",
        "ENG": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/s1/e1/subENG.json"
    },
    "thumbs": [
        {
            "path": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/s1/e1/thumbs/thumb0001.jpg"
        },
        {
            "path": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/s1/e1/thumbs/thumb0002.jpg"
        },
        {
            "path": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/s1/e1/thumbs/thumb0003.jpg"
        },
        {
            "path": "http://biedaflix.pl/api/files/series/Lord_Of_The_Rings/s1/e1/thumbs/thumb0004.jpg"
        }
    ]
}
```


---

## Add Subtitles ##


**Path**


```
POST /addSubtitles
```

**Parameters**

**content-type=multipart/form-data**

Parameter                 | Type    | Description
---------------------------------|---------|------------
`episodeId`         | string  | episode id
`language`       | enum value  | one of two ["PL","ENG"]
`file`          | multipartFile  | file containing subtitles in JSON format

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                            | succes
400 Bad Request            | episode of given id does not exist

# Torrent Status #

**Path**
```
GET /api/status
```

**Parameters**

None

**Response**


HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 Ok                            | all cases

The response is a JSON Array with all torrents currently being tracked

Each element of the array has the fololowing properties:

