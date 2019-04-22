### Token
* **POST /api/token**
* body
```json
{
  "username": "admin",
  "password":  "my_password"
}
```
* return Ok 200
```json
{
  "token": "your JWT encoded access token as a string"
}
```
token claims userid, username, title, email
* return Unauthorized 401
```json
{
  "Message": "Λάθος username ή password"
}
```