
- [Respones](#respones)
  - [Series Status](#series-status)
  - [Light Series Response](#light-series-response)
  - [Full Series Response](#full-series-response)
- [Endpoints](#endpoints)
  - [Create Series](#create-series)
  - [Update Series](#update-series)
  - [Get Series](#get-series)
  - [Get All Series](#get-all-series)
  - [Delete Series](#delete-series)
- [Files](#files)
  - [Add Series Banner](#add-series-banner)
  - [Add Series Logo](#add-series-logo)
# Respones #

While interacting with API you can get 2 different Series responses from the server

## Series Status ##

Both of the series responses contain status enum, which can take one of the following values:

- UNAVAILABLE
- ANNOUNCED
- ONGOING 
- FINISHED 
- NEW_EPISODES

---

## Light Series Response ##

Property    | Type             | Description
------------|------------------|------------
`id`        | string            |
`name`      | string            |
`description` | string          |
`banner`    | URL | url to banner file
`logo`      | URL | url to logo file
`sourceId`  | string            | id of the [Streaming Source](#Streaming-Source) that series is associated with
`status`    | SeriesStatus      | current value of [Series Status Enum](#Series-Status)

**Example**

```yaml

    {
        "id": "5e642efc1ba845391f9e0644",
        "name": "example series",
        "description": "this is a description",
        "banner": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.mp4",
        "logo": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png",
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "FINISHED"
    }

```

---

## Full Series Response ##

Full series response contains all the data that we can find [Light Series Response](#light-series-response) but also an array of [Light Episode Response](#light-episode-response) that are a part of said series.

Property    | Type             | Description
------------|------------------|------------
`id`        | string            |
`name`      | string            |
`description` | string          |
`banner`    | URL | url to banner file
`logo`      | URL | url to logo file
`sourceId`  | string            | id of the [Streaming Source](#Streaming-Source) that series is associated with
`status`    | SeriesStatus      | current value of [Series Status Enum](#Series-Status)
`episodes` | List<[Light Episode Response](#light-episode-response)> | List of episodes in the series, sorted by ***season*** and ***episode number***

**Example**

```yaml

[
    {
        "id": "5e642efc1ba845391f9e0644",
        "name": "example series",
        "description": "this is a example description",
        "banner": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.png",
        "logo": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png",
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "FINISHED",
        "episodes": [
            {
                "id": "5e642f0f1ba845391f9e0645",
                "episodeNumber": 1,
                "seasonNumber": 1,
                "name": "test episode name",
                "status": "NO_SUBTITLES",
                "releaseDate": 1583628031
            }
        ]

    }

```

# Endpoints #

## Create Series ##
**Requires "ADMINISTRATE_SERIES" Authority**

**Path**

```
POST /series
```
***content-type=application/json***

**Request Body**

Parameter           | Required             | Type    | Description
--------------------|-------------|---------|------------
`name`              |    yes          | string  | series name
`description`       |    yes          | string  | series description
`sourceId`          |    yes          | string  | [Streaming Source](#Streaming-Source) ID
`status`           |    yes          | [SeriesStatus](#series-status) | current status of series

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | series successfully created
400 Bad Request                 | all other cases

The response is an instance of newly created series presented in the form of [Light Series Response](#light-series-response)

```yaml

    {
        "id": "5e642efc1ba845391f9e0644",
        "name": "example series",
        "description": "this is a description",
        "banner": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.mp4",
        "logo": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png",
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "FINISHED"
    }

```

---

## Update Series ##
**Requires "ADMINISTRATE_SERIES" Authority**


**Path**

```
PATCH /series/{id}
```

***content-type=application/json***

**Request Params**

Parameter         | Type    
------------------|---------
`id`              | String 

**Request Body**

Parameter           | Required             | Type    | Description
--------------------|-------------|---------|------------
`name`              |    false          | string  | series name
`description`       |    false          | string  | series description
`sourceId`          |    false          | string  | [Streaming Source](#Streaming-Source) ID
`status`           |    false          | [SeriesStatus](#series-status) | current status of series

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
        "banner": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.mp4",
        "logo": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png",
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "NEW_EPISODES"
    }

```

---

## Get Series ##

**Path**


```
GET /series/{id}?showEpisodes={showEpisodes}
```

**Request Params**

Parameter            | Required             | Type    | Description
---------------------|------------|---------|------------
`id`                 |    true          | string  | id of requested series
`showEpisodes`        |    false         | boolean  | whether you want to get full response or light one

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                            | success
400 Bad Request                   | wrong id

the response is either [Light Series Response](#light-series-response) or [Full Series Response](#full-series-response) depending on `showEpisodes`

**Example**

```yaml

    {
        "id": "5e642efc1ba845391f9e0644",
        "name": "name was changed",
        "description": "this is a new description",
        "banner": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.mp4",
        "logo": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png",
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "NEW_EPISODES"
    }

```

---

## Get All Series ##

**Path**


```
GET /series?showEpisodes={showEpisodes}&status={status}&sourceId={id}
```

**Request Params**

Parameter            | Required             | Type    | Description
---------------------|------------|---------|------------
`showEpisodes`        |    false         | boolean  | whether you want to get full response or light one (by default set to false)
`status`                |    false          | [SeriesStatus](#series-status)  | the status you want to filter series by
`sourceId`              | false             | string | [Streaming Source](#Streaming-Source) id you want to filter series by


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                            | all scenarios

the response is an array of either [Light Series Response](#light-series-response) or [Full Series Response](#full-series-response) depending on `showEpisodes`

**Example**

```yaml
[
    {
        "id": "5e642efc1ba845391f9e0644",
        "name": "example series",
        "description": "this is a description",
        "banner": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.png",
        "logo": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png",
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "FINISHED",
        "episodes": [
                {
                    "id": "5e643f605fc20239500cd154",
                    "episodeNumber": 1,
                    "name": "test episode name",
                    "status": "UNAVAILABLE",
                    "releaseDate": 1383628031
                },
                {
                    "id": "5e642f0f1ba845391f9e0645",
                    "episodeNumber": 2,
                    "name": "test episode name",
                    "status": "NO_SUBTITLES",
                    "releaseDate": 1581128031
                }
            ]
        }
    },
    {
        "id": "5e64338c4b9a1b534807be17",
        "name": "another example series",
        "description": "this is also a description",
        "banner": "http://api.example.com/files/series/5e64338c4b9a1b534807be17/banner.png",
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "FINISHED",
        "episodes": [
                {
                    "id": "5e643f645fc40229580cd154",
                    "episodeNumber": 1,
                    "name": "another episode name",
                    "status": "AVAILABLE",
                    "releaseDate": 1583622031
                }
        }
    }
]

```

---

## Delete Series ##
**Requires "ADMINISTRATE_SERIES" Authority**


**Path**


```
DELETE /series/{id}
```

**Request Params**

Parameter         | Type    
------------------|---------
`id`              | String 


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
204 No Content                    | all scenarios

---

# Files #

## Add Series Banner ##

**Requires "ADMINISTRATE_SERIES" Authority**

**Path**
```
POST /series/{id}/banner
```

***content-type=multipart/form-data***

**Request Params**

Parameter          | Type    
-------------------|---------
`file`             | MultipartFile 


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                       | success

---

## Add Series Logo ##

**Requires "ADMINISTRATE_SERIES" Authority**

**Path**
```
POST /series/{id}/logo
```

***content-type=multipart/form-data***

**Request Params**

Parameter          | Type    
-------------------|---------
`file`             | MultipartFile 


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                       | success

---