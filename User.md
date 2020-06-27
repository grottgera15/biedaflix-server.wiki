
- [Responses](#responses)
  - [Standard User Response](#standard-user-response)
- [Endpoints](#endpoints)
  - [Register User](#register-user)
  - [Update User](#update-user)
  - [Delete User](#delete-user)
- [Files](#files)
  - [Add User Avatar](#add-user-avatar)

# Responses #

While interacting with API you can get 2 different User responses from the server


## Standard User Response ###

this is a standard user response available to everyone

Property    | Type    
------------|---------
`id`        | string 
`email`     | string 
`username`  | string 

**Example**
```yaml
{
    "id": "5e61835840284b022c161c5e",
    "email": "example@example.com",
    "username": "admin",
}
```

# Endpoints #

## Register User ##

**Path**


***content-type=application/json***

```
POST /users
```

**Request Body**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`email`                        | string  | email used to access biedaflix
`username`                        | string  | username which you can also use  to acces biedaflix
`password`                        | string  | Password used to access biedaflix


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | user was successfully source was created
400 Bad Request                 | all other cases

---

<!-- ## Get Single User ##

**Path**


```
GET /users/{id}
```

**Request Params**

Parameter                      | Type    | Description
------------------------------------------|---------|-----------
`id`                            | String | id of wanted user

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | success
400 Bad Request                 | invalid id

response is an instance of [Standard User Response](#Standard-User-Response)

**Example**

```yaml
{
    "id": "5e61835840284b022c161c5e",
    "email": "example@example.com",
    "username": "admin"
}

```

--- -->

<!-- ## Get Users ##

---

**Path**


```
GET /users
```

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                       | all scenarios

response is a list of [Standard User Response](#Standard-User-Response)

**Example**

```yaml
[
    {
        "id": "5e615ffa0b38af2ce185340b",
        "email": "test.email@gmail.com",
        "username": "boladar"
    },
    {
        "id": "5e61835840284b022c161c5e",
        "email": "example@example.com",
        "username": "admin"
    },
    {
        "id": "5e6193d940284b022c161c5f",
        "email": "zest.email@gmail.com",
        "username": "balodar1"
    }
]
``` -->

## Update User ##

**Path**

```
PATCH /users/{id}
```

***content-type=application/json***

**Request Params**

Parameter          | Required            | Type    
-------------------|---------------------|---------
`id`               |    true            | String 


** Request Body **

Parameter          | Required            | Type    
-------------------|---------------------|---------
`username`         |    false            | String 
`email`            |    false            | String
`password`         |    false            | String


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                          | success
400 Bad Request                 | invalid id or data

response is an instance of 
[Standard User Response](#Standard-User-Response)

**Example**

```yaml
{
    "id": "5e61835840284b022c161c5e",
    "email": "supermail@hotmail.com",
    "username": "admin"
}
```

# Files #

## Add User Avatar ## 

**Path**
```
POST /users/{id}/avatar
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