- [Administrating Users](#administrating-users)
    - [Respones](#responses)
        - [Administrative User Response](#administrative-user-response)
    - [Endpoints](#endpoints)
        - [Get Single Administrative User](#get-single-administrative-user)
        - [Get Users](#get-users)
        - [Update User](#update-user)
        - [Delete User](#delete-user)
# Administrating Users #

## Responses ##

while interacting with administration of users as an admin you can encounter one user response

### User Administrative Response ###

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
---

## Endpoints ##

### Get Single Administrative User ###

**Requires "ADMINISTRATE_USERS" Authority**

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

response is an instance of [Administrative User Response](#User-Administrative-Response)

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

### Get Users ###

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

### Update User ###

**Requires "ADMINISTRATE_USERS" Authority**


**Path**
```
PUT /admin/users/{id}
```

***content-type=application/json***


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

**Requires "ADMINISTRATE_USERS" Authority**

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