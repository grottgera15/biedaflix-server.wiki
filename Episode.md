
- [Responses](#responses)
  - [Light Episode Response](#light-episode-response)
  - [Full Episode Response](#full-episode-response)
- [Endpoints](#endpoints)
  - [Create Episode](#create-episode)
  - [Update Episode](#update-episode)
  - [Get Episode](#get-episode)
  - [Delete Episode](#delete-episode)
- [Files](#files)
  - [Add Subtitles](#Add-Subtitles)

# Episode Status #

Current state of each episode is described using EpisodeStatus enum can be one of the following:

    - UNAVAILABLE
    - NO_SUBTITLES
    - AVAILABLE

In the current version you cannot change episode status yourself, the system changes it automatically each time you update the episode.


# Responses #

While interacting with API you can get 2 different episode responses from the server

## Light Episode Response ##

Property                         | Type    | Description
----------------------------------|---------|------------
`id`                        | string  | [Series](#Series) id
`episodeNumber`                    | int     | episode number in season
`seasonNumber`                      | int  | season this episode belongs to
`name`                            | string     | episode name
`status`                          | [Series Status Enum](#Series-Status)  | current value of [Series Status Enum](#Series-Status)
`releaseDate`                     | date    | releaseDate

**Example**

```yaml
{
    "id": "5e643f605fc20239500cd154",
    "episodeNumber": 1,
    "seasonNumber": 1,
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
`seasonNumber`  | int  | season this episode belongs to
`name`   | string  | episode name
`status`                          | [Series Status Enum](#Series-Status)  | current value of [Series Status Enum](#Series-Status)
`releaseDate` | Date | release date of the episode
`seriesId` | string | ID of series episode belongs to
`videos` | HashMap | hash map containing links to video assets associated with given quality [1080,720,480]
`subtitles` | HashMap | hash map containing links to subtitle assets associated with given language ["PL","ENG"]
`thumbs` | Array | array of urls pointing to thumb images
`nextEpisode` | [Light Episode Response](#Light-Episode-Response) | Light episode response of the next episode


thumbs property is usually a really long array but for simplicity in the following example it's cut.

**Example**

```yaml
{
    "id": "5e642f0f1ba845391f9e0645",
    "episodeNumber": 3,
    "seasonNumber": 1,
    "name": "test episode name",
    "status": "AVAILABLE",
    "releaseDate": 1383628031
    "seriesId": "75sa542f0f1bae335391f9e05",
    "videos": {
        "1080": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/1080.mp4",
        "720": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/720.mp4",
        "480": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/480.mp4"
    },
    "subtitles": {
        "PL": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/subPL.json"
    },
    "thumbs": [
        "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0001.jpg"
        ,
        "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0002.jpg"
        ,
        "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0003.jpg"
        ,
        "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0004.jpg"
        ,
        "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0005.jpg"
        ,
        "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0006.jpg"
    ],
    "nextEpisode" : {
        "id": "5e643f605fc20239500cd154",
        "episodeNumber": 4,
        "seasonNumber": 1,
        "name": "next test episode",
        "status": "AVAILABLE",
        "releaseDate": 1383628031
    }
}

```

# Endpoints #

## Create Episode ##
**Requires "ADMINISTRATE_SERIES" Authority**

**Path**

```
POST /episodes
```

***content-type=application/json***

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
201 Created                     | episode successfully created
400 Bad Request                 | all other cases

The response is an instance of newly created episode presented in the form of [Episode Light Response](#light-episode-response)

```yaml

{
    "id": "5e643f605fc20239500cd154",
    "episodeNumber": 1,
    "seasonNumber": 1,
    "name": "test episode name",
    "status": "UNAVAILABLE",
    "releaseDate": 1383628031
}

```

---

## Update Episode ##
**Requires "ADMINISTRATE_SERIES" Authority**


**Path**

```
PATCH /episodes/{id}
```

***content-type=application/json***

**Request Params**

Parameter                      | Type    | Description
------------------------------------------|---------|-----------
`id`                            | String | id of episode you want to update

**Request Body**

Parameter             |  Required          | Type    | Description
----------------------|-----------|---------|------------
`seriesId`            |    false       | string  | [Series](#Series) id
`seasonNumber`        |    false       | int     | season number
`episodeNumber`       |    false       | int     | episode number
`name`                |    false       | string  | episode name / title
`releaseDate`         |    false       | date    | releaseDate
`magnetLink`          |    false       | string  | magnet link to corresponding torrent


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | episode successfully patched
400 Bad Request                 | all other cases

The response is an instance of freshly patched episode presented in the form of [Light Episode Response](#light-episode-response)

```yaml

    {
    "id": "5e643f605fc20239500cd154",
    "episodeNumber": 1,
    "seasonNumber": 1,
    "name": "patched episode name",
    "status": "UNAVAILABLE",
    "releaseDate": 1383628031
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
    "seasonNumber" : 2,
    "name": "test episode name",
    "status": "AVAILABLE",
    "releaseDate": 1383628031,
    "seriesId": "75sa542f0f1bae335391f9e05",
    "videos": {
        "1080": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/1080.mp4",
        "720": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/720.mp4",
        "480": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/480.mp4"
    },
    "subtitles": {
        "PL": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/subPL.json"
    },
    "thumbs": [
        "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0001.jpg"
        ,
            "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0002.jpg"
        ,
            "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0003.jpg"
        ,
            "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0004.jpg"
        ,
           "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0005.jpg"
        ,
           "http://api.example.com/files/series/5e642efc1ba845391f9e0644/5e642f0f1ba845391f9e0645/thumbs/thumb0006.jpg"
    ],
    "nextEpisode" : {
        "id": "5e643f605fc20239500cd154",
        "episodeNumber": 4,
        "seasonNumber": 2,
        "name": "next test episode",
        "status": "AVAILABLE",
        "releaseDate": 1383628031
    }
}

```

---

## Delete Episode ##
**Requires "ADMINISTRATE_SERIES" Authority**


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

# Files #

## Add Subtitles ##

**Requires "ADMINISTRATE_SERIES" Authority**

**Path**
```
POST /episodes/{id}/subtitles
```

***content-type=multipart/form-data***

**Request Params**

Parameter          | Type    
-------------------|---------
`langauge`         | Java Locale
`file`             | MultipartFile 


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                       | success

---