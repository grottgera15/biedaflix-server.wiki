
- [Response](#response)
  - [Hdd Response](#hdd-response)
- [Endpoint](#endpoint)
  - [Get Status](#get-status)

# Response #

While interacting with API you can get following response from the server

## Hdd Response ##
Property                         | Type    | Description
----------------------------------|---------|------------
`freeSpace`                        | double  | free space you can use in GB
`maxSpace`                         | double    | max space avaiable on server in GB
`usedSpace`                        | double     | used space on server in GB

**Example**

```yaml
{
    "freeSpace": 1.6551871271803975,
    "maxSpace": 2.0,
    "usedSpace": 0.3448128728196025
}
```

# Endpoint #

## Get Status ##

**Path**

```
GET /hdd
```

**Response**

HTTP Status Code                  | Scenario
----------------------------------|---------------------
200 OK                            | success

the response is an instance of [Hdd Response](#hdd-response)

**Example**

```yaml
{
    "freeSpace": 1.6551871271803975,
    "maxSpace": 2.0,
    "usedSpace": 0.3448128728196025
}
```