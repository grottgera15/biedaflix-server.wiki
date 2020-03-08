
- [Responses](#responses)
  - [Standard User Response](#standard-user-response)
  - [Administrative User Response](#administrative-user-response)
- [Endpoints](#endpoints)
  - [Register User](#register-user)
  - [Get Single Administrative User](#get-single-administrative-user)
  - [Get Single User](#get-single-user)
  - [Get All Users](#get-all-users)
  - [Update User](#update-user)
  - [Delete User](#delete-user)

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

## Administrative User Response ##

this response contains all the data that you can find in [Standard User Response](#Standard-User-Response) plus information regarding permissions and user acceptance

Property    | Type    | Description
------------|---------|-------------
`id`        | string |
`email`     | string |
`username`  | string |
`roles`     | List  | this is a list containing [Roles]() that user has
`accepted`   | bool  | this boolean requlates whether user can actually log in or not (depending on [application settings]())

**Example**

```yaml
{
    "id": "5e61835840284b022c161c5e",
    "email": "example@example.com",
    "username": "admin",
    "roles": [
      {
        "id": "5e6181649d8fa7728873c68f",
        "name": "admin",
        "allowedOperations": [
            "ADMINISTRATE_SOURCES",
            "ADMINISTRATE_USERS",
            "ADMINISTRATE_SERIES"
        ]
      }
    ],
    "accepted": true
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

## Get Single Administrative User ##

**Path**


```
GET /admin/users/{id}
```

**Request Params**

Parameter                      | Type    | Description
------------------------------------------|---------|-----------
`id`                            | String | id of wanted user

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                          | success
400 Bad Request                 | invalid id

response is an instance of [Administrative User Response](#ad)

**Example**

```yaml
{
    "id": "5e61835840284b022c161c5e",
    "email": "example@example.com",
    "username": "admin",
    "roles": [
      {
        "id": "5e6181649d8fa7728873c68f",
        "name": "admin",
        "allowedOperations": [
            "ADMINISTRATE_SOURCES",
            "ADMINISTRATE_USERS",
            "ADMINISTRATE_SERIES"
        ]
      }
    ],
    "accepted": true
  }
```
---

## Get Single User ##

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

---

## Get All Users ##

There are two ways to get all users the first one is for normal usage to get a list of [Standard User Response](#Standard-User-Response)

The second one is intended for administrative ( which means it requires special [Authority]() ) usage and returns [Administrative User Response](#Administrative-User-Response)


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
```

---

**Path**

```
GET /admin/users?roleId={roleID}&accepted={accepted}
```

**Request Params**

Parameter          | Required              | Type    | Description
-------------------|-----------------------|---------|-----------
`roleId`           | false                  | String | [Role ID]() you want to filter users by, if no value is given endpoint returns users with all roles
`accepted`         | false                  | bool   | filter users by their acceptance state


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 Ok                            | valid request params and answer
400 Bad Request                 | all other cases

Response is a list of [Administrative User Response](#Administrative-User-Response)

**Example**

```yaml
[
    {
        "id": "5e615ffa0b38af2ce185340b",
        "email": "test.email@gmail.com",
        "username": "boladar",
        "roles": [],
        "accepted": true
    },
    {
        "id": "5e61835840284b022c161c5e",
        "email": "example@example.com",
        "username": "admin",
        "roles": [
            {
                "id": "5e6181649d8fa7728873c68f",
                "name": "admin",
                "allowedOperations": [
                    "PUT",
                    "PATCH",
                    "DELETE",
                    "READ",
                    "ADMINISTRATE_USERS",
                    "ADMINISTRATE_SERIES"
                ]
            }
        ],
        "accepted": true
    },
    {
        "id": "5e6193d940284b022c161c5f",
        "email": "zest.email@gmail.com",
        "username": "balodar1",
        "roles": [],
        "accepted": false
    }
]
```

---

## Update User ##

There are two separate endpoints for updating user data, first one is for users themselves to change information or login credentials

second one is for administrators to change user's permissions and acceptance

---

**Path**

***content-type=multipart/form-data***


```
PATCH /users/{id}
```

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

---

**Path**

***content-type=application/json***

```
PUT /admin/users/{id}
```

**Request Params**

Parameter                      | Type    | Description
------------------------------------------|---------|-----------
`id`                            | String | id of wanted user

**Request Body**

Property    | Type    | Description
------------|---------|-------------
`roles`     | List of strings | list of id's of roles that you want to assign to user
`accepted`  | bool  | this boolean requlates whether user can actually log in or not (depending on [application settings]())

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                          | success
400 Bad Request                 | invalid id or data

response is an instance of [Administrative User Response](#Administrative-User-Response)

**Example**

```yaml
{
    "id": "5e615ffa0b38af2ce185340b",
    "email": "test.email@gmail.com",
    "username": "boladar",
    "roles": [],
    "accepted": false
}
```

---

## Delete User ##

**Path**


```
DELETE /users/{id}
```

**Request Params**

Parameter          | Required            | Type    
-------------------|---------------------|---------
`id`               |    true            | String 


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
204 NO Content                    | all scenarios

---