### Token
* **POST /api/token**
* body
```json
{
  "username": "admin",
  "password":  "my_password"
}
```
* return 
```json
{
  "token": "your JWT encoded access token as a string"
}
```
