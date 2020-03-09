
- [Responses](#responses)
  - [Light Episode Response](#light-episode-response)
  - [Full Episode Response](#full-episode-response)
- [Endpoints](#endpoints)
  - [Create Episode](#create-episode)
  - [Update Episode](#update-episode)
  - [Get Episode](#get-episode)
  - [Delete Episode](#delete-episode)

# Responses #

While interacting with API you can get 2 different episode responses from the server

## Light Episode Response ##

Property                         | Type    | Description
----------------------------------|---------|------------
`id`                        | string  | [Series](#Series) id
`episodeNumber`                    | int     | episode number in season
`name`                            | string     | episode name
`status`                          | [Series Status Enum](#Series-Status)  | current value of [Series Status Enum](#Series-Status)
`releaseDate`                     | date    | releaseDate

**Example**

```yaml
{
    "id": "5e643f605fc20239500cd154",
    "episodeNumber": 1,
    "name": "test episode name",
    "status": "UNAVAILABLE",
    "releaseDate": 1383628031
}
```

---

## Full Episode Response ##

Full series response contains all the data that we can find [Light Episode Response](#light-episode-response) but also all the data regarding files associated with episode.

Property    | Type    | Description
------------|---------|------------
`id`        | string | ID of the episode
`episodeNumber` | int | episode number in season
`name`   | string  | episode name
`status`                          | [Series Status Enum](#Series-Status)  | current value of [Series Status Enum](#Series-Status)
`releaseDate` | Date | release date of the episode
`videoSources` | HashMap | hash map containing links to video assets associated with given quality [1080,720,480]
`subtitles` | HashMap | hash map containing links to subtitle assets associated with given language ["PL","ENG"]
`thumbs` | Array | array of objects containing path to thumb assets

thumbs property is usually a really long array but for simplicity in the following example it's cut.

**Example**

```yaml
{
    "id": "5e642f0f1ba845391f9e0645",
    "episodeNumber": 3,
    "name": "test episode name",
    "status": "AVAILABLE",
    "releaseDate": 1383628031
    "videoSources": {
        "1080": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/1080.mp4",
        "720": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/720.mp4",
        "480": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/480.mp4"
    },
    "subtitles": {
        "PL": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/subPL.json"
    },
    "thumbs": [
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0001.jpg"
        },
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0002.jpg"
        },
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0003.jpg"
        },
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0004.jpg"
        },
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0005.jpg"
        },
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0006.jpg"
        }
    ]
}

```

# Endpoints #

## Create Episode ##

**Path**

***content-type=application/json***

```
POST /episodes
```

**Request Body**

Parameter             |  Required          | Type    | Description
----------------------|-----------|---------|------------
`seriesId`            |    true       | string  | [Series](#Series) id
`seasonNumber`        |    true        | int     | season number
`episodeNumber`       |    true       | int     | episode number
`name`                |    true       | string  | episode name / title
`releaseDate`         |    true       | date    | releaseDate
`magnetLink`          |    false       | string  | magnet link to corresponding torrent

Note that if you provide episode with magnetLink it will automatically start downloading and converting later


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | series successfully created
400 Bad Request                 | all other cases

The response is an instance of newly created episode presented in the form of [Episode Light Response](#light-episode-response)

```yaml

{
    "id": "5e643f605fc20239500cd154",
    "episodeNumber": 1,
    "name": "test episode name",
    "status": "UNAVAILABLE",
    "releaseDate": 1383628031
}

```

---

## Update Episode ##

**Path**

***content-type=application/json***

```
PATCH /episodes/{id}
```

**Request Params**

Parameter                      | Type    | Description
------------------------------------------|---------|-----------
`id`                            | String | id of episode you want to update

**Request Body**

Parameter           | Required             | Type    | Description
--------------------|-------------|---------|------------
`name`              |    yes          | string  | series name
`description`       |    yes          | string  | series description
`sourceId`          |    yes          | string  | [Streaming Source](#Streaming-Source) ID
`status`           |    yes          | [SeriesStatus](#series-status) | current status of series
`banner`            |    yes          | multipartFile | series banner
`logo`              |    yes          | multipartFile | series logo

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | series successfully patched
400 Bad Request                 | all other cases

The response is an instance of freshly patched series presented in the form of [Light Series Response](#light-series-response)

```yaml

    {
        "id": "5e642efc1ba845391f9e0644",
        "name": "name was changed",
        "description": "this is a new description",
        "banner": {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.mp4"
        },
        "logo": {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png"
        },
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "NEW_EPISODES"
    }

```

---

## Get Episode ##

**Path**

```
GET /episodes/{id}
```

**Request Params**

Parameter            | Required             | Type    | Description
---------------------|------------|---------|------------
`id`                 |    true          | string  | id of requested episode

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                            | success
400 Bad Request                   | wrong id

the response is an instance of [Episode Full Response](#full-episode-response)

**Example**

```yaml
{
    "id": "5e642f0f1ba845391f9e0645",
    "episodeNumber": 3,
    "name": "test episode name",
    "status": "AVAILABLE",
    "releaseDate": 1383628031
    "videoSources": {
        "1080": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/1080.mp4",
        "720": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/720.mp4",
        "480": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/480.mp4"
    },
    "subtitles": {
        "PL": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/subPL.json"
    },
    "thumbs": [
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0001.jpg"
        },
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0002.jpg"
        },
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0003.jpg"
        },
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0004.jpg"
        },
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0005.jpg"
        },
        {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0006.jpg"
        }
    ]
}

```

---

## Delete Episode ##

**Path**


```
DELETE /episodes/{id}
```

**Request Params**

Parameter          | Type    
-------------------|---------
`id`               | String 


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
204 NO Content                    | all scenarios

---