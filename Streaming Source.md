
- [Respones](#respones)
- [Standard Streaming Source Response](#standard-streaming-source-response)
- [Endpoints](#endpoints)
  - [Create Streaming Source](#create-streaming-source)
  - [Update Streaming Source](#update-streaming-source)
  - [Get All Sources](#get-all-sources)
  - [Delete Source](#delete-source)

---

# Respones #

While interactiong with Streaming Sources , server can retrun only one type of response object

# Standard Streaming Source Response #

this is a standard respone for Streaming Source object, it has following properties

Property    | Type   
------------|---------
`id`        | string 
`name`      | string 
`path`  | string 


```yaml

{
    "id": "5e6254474a98c317eab36e41",
    "name": "example",
    "path": "http://api.example.com/files/StreamingServiceSource/example.png"
}

```

----

# Endpoints #

## Create Streaming Source ##


**Path**
```
POST /streamingSources
```

**content-type=multipart/form-data**

**Request Body**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`name`                        | string  | streaming service name
`logo`                        | multipartFile  | streaming service logo

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | streaming source was created
400 Bad Request                 | all other cases

The response is a [Standard Streaming Source Response](#Standard-Streaming-Source-Response)

```json
{
        "id": "5e3770e86c5d61571b3dff8a",
        "name": "example",
        "path": "http://api.example.pl/files/StreamingServiceSource/example.png"
}
```

---

## Update Streaming Source ##

**Path**
```
PATCH /streamingSources/{id}
```

**content-type=multipart/form-data**

**Request Params**

Parameter           | Required             | Type    | Description
--------------------|-------------|---------|---------------------
`id`                | true          | string | id of streaming service you want to update

**Request Body**

Parameter           | Required             | Type    | Description
--------------------|-------------|---------|---------------------
`name`              | false         | string  | streaming service name
`logo`              | false         | multipartFile  | streaming service logo


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | streaming source was created
400 Bad Request                 | all other cases


The response is an updated [Standard Streaming Source Response](#Standard-Streaming-Source-Response)

```json
{
        "id": "5e3770e86c5d61571b3dff8a",
        "name": "example",
        "path": "http://api.example.pl/files/StreamingServiceSource/example.png"
}
```


---

## Get All Sources ##

**Path**
```
GET /streamingSources
```

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 Ok                            | all cases


The response is a an array with all available streaming services
represented as [Standard Streaming Source Response](#Standard-Streaming-Source-Response)

**Example**


```json
[
    {
        "id": "5e3770e86c5d61571b3dff8a",
        "name": "example",
        "path": "http://api.example.com/files/StreamingServiceSource/example.png"
    },
    {
        "id": "5e3772ec6c5d61571b3dff8b",
        "name": "another example",
        "path": "http://api.example.com/files/StreamingServiceSource/another_example.png"
    }
]
```

## Delete Source ##

This endpoint allows you to delete Streaming Source, but if source is associated with series,
this endpoint will return list of all the series that use said source

**Path**
```
DELETE /streamingSources/{id}
```

**Request Params**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`id`                              | string  | id of streaming source you want to delete

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
204 No Content                    | succesfully deleted source
400 Bad Request                   | some series still use this source

If source was succesfully deleted no response body would be given, in other case
this endpoint returns an object containg error message and list of [Light Series Responses](#)

**Example**

```yaml
{
    "associatedSeries": [
        {
            "id": "5e62579c4a98c317eab36e43",
            "name": "Example Series",
            "description": "this is a description",
            "banner": {
                "path": "http://api.example.com/files/series/5e62579c4a98c317eab36e43/banner.json"
            },
            "logo": {
                "path": "http://api.example.com/files/series/5e62579c4a98c317eab36e43/logo.jpg"
            },
            "sourceId": "5e6254474a98c317eab36e41",
            "status": "FINISHED"
        },
        {
            "id": "5e6257a34a98c317eab36e44",
            "name": "Another Series",
            "description": "this is a description",
            "banner": {
                "path": "http://api.example.com/files/series/5e6257a34a98c317eab36e44/banner.json"
            },
            "logo": {
                "path": "http://api.example.com/files/series/5e6257a34a98c317eab36e44/logo.jpg"
            },
            "sourceId": "5e6254474a98c317eab36e41",
            "status": "FINISHED"
        }
    ],
    "message": "you cannot delete this StreamingSource, as it is used in the following associatedSeries"
}

```