# Accounts
* [Create](#accounts-create)

## Accounts Create

### Request
```http
POST /v1/accounts/
```
```json
{
  "device_id": "1234"
}
```
### Success: no existing device id
```http
201 Created
```
```json
{
  "id": "some-account-uuid",
  "created": "1970-01-01T12:34:56",
}
```
### Fail: device id already exist
```http
400 Bad Request
```
```json
{
  "device_id": "Device id already exists"
}
```