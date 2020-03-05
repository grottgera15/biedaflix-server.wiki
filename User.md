# Responses #

While interacting with api you can get 2 different User responses from the server


## Standard User Response ###

this is a standard user response available to everyone

Property    | Type    
------------|---------
`id`        | string 
`email`     | string 
`username`  | string 

**Example**
```javascript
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

```javascript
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
  }
```