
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
`banner`    | MediaFileResponse | [Media File Response](#Media-File-Response) that links to series banner
`logo`      | MediaFileResponse | [Media File Response ](#Media-File-Response) that links to series logo
`sourceId`  | string            | id of the [Streaming Source](#Streaming-Source) that series is associated with
`status`    | SeriesStatus      | current value of [Series Status Enum](#Series-Status)

**Example**

```yaml

    {
        "id": "5e642efc1ba845391f9e0644",
        "name": "example series",
        "description": "this is a description",
        "banner": {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.mp4"
        },
        "logo": {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png"
        },
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "FINISHED"
    }

```

---

## Full Series Response ##

Full series response contains all the data that we can find [Light Series Response](#light-series-response) but also an array of [Light Episode Response](#light-episode-response)

Property    | Type             | Description
------------|------------------|------------
`id`        | string            |
`name`      | string            |
`description` | string          |
`banner`    | MediaFileResponse | [Media File Response](#Media-File-Response) that links to series banner
`logo`      | MediaFileResponse | [Media File Response ](#Media-File-Response) that links to series logo
`sourceId`  | string            | id of the [Streaming Source](#Streaming-Source) that series is associated with
`status`    | SeriesStatus      | current value of [Series Status Enum](#Series-Status)

**Example**

```yaml

[
    {
        "id": "5e642efc1ba845391f9e0644",
        "name": "example series",
        "description": "this is a example description",
        "banner": {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.png"
        },
        "logo": {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png"
        },
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "FINISHED",
        "seasons": {
            "1": [
                {
                    "id": "5e642f0f1ba845391f9e0645",
                    "episodeNumber": 1,
                    "name": "test episode name",
                    "status": "NO_SUBTITLES",
                    "releaseDate": 1583628031
                }
            ]
        }
    }

```

# Endpoints #

## Create Series ##

**Path**

***content-type=multipart/form-data***

```
POST /series
```

**Request Body**

Parameter           | Required             | Type    | Description
--------------------|-------------|---------|------------
`name`              |    yes          | string  | series name
`description`       |    yes          | string  | series description
`sourceId`          |    yes          | string  | [Streaming Source](#Streaming-Source) ID
`status`           |    yes          | [SeriesStatus](#series-status) | current status of series
`banner`            |    no          | multipartFile | series banner
`logo`              |    no          | multipartFile | series logo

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
        "banner": {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.mp4"
        },
        "logo": {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png"
        },
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "FINISHED"
    }

```

---

## Update Series ##

**Path**

***content-type=multipart/form-data***

```
PATCH /series/{id}
```

**Request Params**

Parameter         | Type    
------------------|---------
`id`              | String 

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

## Get Series ##

**Path**


```
GET /series/{id}?showSeasons={showSeasons}
```

**Request Params**

Parameter            | Required             | Type    | Description
---------------------|------------|---------|------------
`id`                 |    true          | string  | id of requested series
`showSeasons`        |    false         | boolean  | whether you want to get full response or light one

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                            | success
400 Bad Request                   | wrong id

the response is either [Light Series Response](#light-series-response) or [Full Series Response](#full-series-response) depending on `showSeasons`

**Example**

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

## Get All Series ##

**Path**


```
GET /series?showSeasons={showSeasons}&status={status}&sourceId={id}
```

**Request Params**

Parameter            | Required             | Type    | Description
---------------------|------------|---------|------------
`showSeasons`        |    false         | boolean  | whether you want to get full response or light one (by default set to false)
`status`                |    false          | [SeriesStatus](#series-status)  | the status you want to filter series by
`sourceId`              | false             | string | [Streaming Source](#Streaming-Source) id you want to filter series by


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                            | all scenarios

the response is an array of either [Light Series Response](#light-series-response) or [Full Series Response](#full-series-response) depending on `showSeasons`

**Example**

```yaml
[
    {
        "id": "5e642efc1ba845391f9e0644",
        "name": "example series",
        "description": "this is a description",
        "banner": {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/banner.png"
        },
        "logo": {
            "path": "http://api.example.com/files/series/5e642efc1ba845391f9e0644/logo.png"
        },
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "FINISHED",
        "seasons": {
            "1": [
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
        "banner": {
            "path": "http://api.example.com/files/series/5e64338c4b9a1b534807be17/banner.png"
        },
        "logo": {
            "path": null
        },
        "sourceId": "5e60f2a434398a6a8b7687b8",
        "status": "FINISHED",
        "seasons": {
            "1" : [
                {
                    "id": "5e643f645fc40229580cd154",
                    "episodeNumber": 1,
                    "name": "another episode name",
                    "status": "AVAILABLE",
                    "releaseDate": 1583622031
                }
            ]
        }
    }
]

```

---

## Delete Series ##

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