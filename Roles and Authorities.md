# Roles and Authorities #

To access some of the API endpoints users neeed to have special [Authorities](#)

# Table Of Content #
- [Roles and Authorities](#roles-and-authorities)
- [Table Of Content](#table-of-content)
- [Authorities](#authorities)
- [Responses](#responses)
  - [Role Response](#role-response)
- [Endpoints](#endpoints)
  - [Get All Operations](#get-all-operations)
  - [Add Role](#add-role)
  - [Get All Roles](#get-all-roles)
  - [Update Role](#update-role)
  - [Delete Role](#delete-role)

# Authorities #

Authority or operation is a string value associated with enum on the backend, that let's certain users acces endpoints with required authorities


Operation            | Description
---------------------|------------
`ADMINISTRATE_SOURCES`| let's user modify [Streaming Source](#Streaming-Source)
`ADMINISTRATE_USERS`| let's user modify users roles and acceptance
`ADMINISTRATE_SERIES`| let's user modify [Series](#Series)


While operations are static ( you can still get list of all available endpoints through endpoint  [Get All Operations](#Get-All-Operations) ), roles are not and can be managed through a set of endpoints described in this section of the wiki

---

# Responses #

While interactiong with roles, server can retrun only one type of response object

## Role Response ##

this is a standard respone for role object, it has following properties

Property    | Type    | Description
------------|---------|-------------
`id`        | string |
`name`      | string |
`allowedOperations`  | List | Contains all [Authorities](#Authorities) that are assigned to role


```yaml

{
    "id": "5e623bfb4a98c317eab36e3f",
    "name": "admin",
    "allowedOperations": [
        "ADMINISTRATE_SOURCES",
        "ADMINISTRATE_USERS",
        "ADMINISTRATE_SERIES"
    ]
}

```
----

# Endpoints #

## Get All Operations ##



**Path**


```
GET /operations
```

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                       | all scenarios

response is a list of all available [Authorities](#Authorities)


**Example**


```yaml
[
    "ADMINISTRATE_SOURCES",
    "ADMINISTRATE_USERS",
    "ADMINISTRATE_SERIES"
]
```

---

## Add Role ##

**Path**

**content-type=application/json**

```
POST /role
```

**Request Body**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`name`                           | string  | unique role name
`allowedOperations`              | List  | list of string values which represent certain authorities, possible options are described in [Authorities section](#Authorities)


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | role was succesfully created
400 Bad Request                 | all other cases

---

## Get All Roles ##

**Path**

```
GET /roles
```

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                     | all scenarios

Response is a list of [Role Response](#Role-Response) objectsd

**Example**

```yaml

[
    {
        "id": "5e623bfb4a98c317eab36e3f",
        "name": "admin",
        "allowedOperations": [
            "ADMINISTRATE_SOURCES",
            "ADMINISTRATE_USERS",
            "ADMINISTRATE_SERIES"
        ]
    },
    {
        "id": "5e623ec54a98c317eab36e40",
        "name": "Custom Role",
        "allowedOperations": [
            "ADMINISTRATE_USERS",
            "ADMINISTRATE_SERIES"
        ]
    }
]

```

---

## Update Role ##

**Path**

**content-type=application/json**

```
PUT /role?id={id}
```

**Request Params**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`id`                              | string  | id of role you want to update


**Request Body**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`name`                           | string  | unique role name
`allowedOperations`              | List  | list of string values which represent certain authorities, possible options are described in [Authorities section](#Authorities)


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                          | role was succesfully updated
400 Bad Request                 | all other cases

---

## Delete Role ##

Using this endpoint you can delete  requested role, please do keep in mind that if you delete a role all users will lose authorities assigned with said role.

**Path**

```
DELETE /role?id={id}
```

**Request Params**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`id`                              | string  | id of role you want to delete

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
204 No Content                    | all scenarios