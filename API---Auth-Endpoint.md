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
token claims 
1. userid
2. username
3. title
4. email
5. role
   * Viewer readonly rights
   * Administrator all actions on all sites
   * Manager all actions on sites within the sites claim
6. sites (comma seperated site id strings that the user manages)

* return Unauthorized 401
```json
{
  "Message": "Λάθος username ή password"
}
```