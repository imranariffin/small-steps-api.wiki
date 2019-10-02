# Goals
* [Create](#goals-create)
* [List](#goals-list)
* [Delete](#goals-delete)

## Goals Create

### Example: valid request

#### Request
```http
POST /v1/goals/
```
```json
{
  "text": "some-goals"
}
```

#### Response
```http
201 CREATED
```
```json
{
  "created": "1970-01-01T12:34:56",
  "id": "69c0a292-6c33-4895-9a35-22e4448b187b",
  "text": "some-goals"
}
```

## Goals List
```http
GET /v1/goals/
```

#### Response
```http
200 OK
```
```json
{
  "goals": [
    {
      "created": "2003-01-01T12:34:56",
      "id": "69c0a292-6c33-4895-9a35-22e4448b187b",
      "text": "some-goals-latest"
    },
    {
      "created": "2002-01-01T12:34:56",
      "id": "7f927688-b450-4eb4-aa28-1739102a70d6",
      "text": "some-goals"
    },
    {
      "created": "2001-01-01T12:34:56",
      "id": "68cc1ed9-20b8-485a-ac6c-2566965332ea",
      "text": "some-goals-earliest"
    }
  ]
}
```

## Goals Delete
```http
DELETE /v1/goals/<goal_id>/
```

#### Response
```http
200 OK
```
```json
{
  "datetime_deleted": "1970-01-01T12:34:56",
  "id": "abcde-12345",
}
```
```http
400 BAD REQUEST
```
```json
{
  "goal_id": "Goal with id abcde-12345 not found"
}
```