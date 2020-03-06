# Authentication #

Biedaflix uses JWT to authenticate, based on system described in this blog post
which I strongly recommend to read to fully understand  the process

https://hasura.io/blog/best-practices-of-using-jwt-with-graphql/


The Authentication system uses 3 cookies

Cookie Name               | Description
--------------------------|---------------------
`refresh_token`           | HTTP only cookie containing Id which is associated to currently logged in user
`jwt_token`               | contains jwt token which parameters are described below
`jwt_token_expiry`        | contains UNIX timestamp which represents expiry time of jwt in `jwt_token` cookie


JWT inside `jwt_token` cookie after decoding contains [Administrative User Response](#Administrative-User-Response)

```json
{
  "user": {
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
  "iat": 1583448934,
  "exp": 1583449834
}
```

## Register ##

**Path**
```
POST /register
```

**content-type=application/json**

**Request Body**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`email`                        | string  | email used to access biedaflix
`username`                        | string  | username which you can also use  to acces biedaflix
`password`                        | string  | Password used to access biedaflix

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
201 Created                     | user was created
400 Bad Request                 | all other cases

---

## Login ##

**Path**
```
POST /login
```
**content-type=application/json**

**Request Body**

Parameter                         | Type    | Description
----------------------------------|---------|------------
`login`                           | string  | either email or username
`password`                        | string  | Password used to access biedaflix


**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                            | success
401 Unauthorized                  | authorization failed which means either bad credentials or user is not accepted to access biedaflix

Upon succesful authorization this endpoint will set all three cookies