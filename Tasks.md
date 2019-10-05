# Tasks
* [Create](#tasks-create)
* [List](#tasks-list)

## Tasks Create

### Request
```http
POST /v1/tasks/
```
```json
{
  "parent_id": "abc-123",
  "text": "some-text"
}
```
### Response
```http
201 CREATED
```
```json
{
  "created": "1970-01-01T12:34:56",
  "id": "pqr-456",
  "parent_id": "abc-123",
  "text": "some-text"
}
```
#### Parent does not exist
```http
400 BAD REQUEST
```
```json
{
  "parent_id": "Parent with id abc-123 does not exist",
  "text": "some-text"
}
```
#### Parent id is missing
```http
POST /v1/tasks/
```
```json
{
  "text": "some-text"
}
```
```http
400 BAD REQUEST
```
```json
{
  "parent_id": "This field is required"
}
```
#### Text is missing
```http
POST /v1/tasks/
```
```json
{
  "parent_id": "abc-123"
}
```
```http
400 BAD REQUEST
```
```json
{
  "text": "This field is required"
}
```