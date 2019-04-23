* **Hub Endpoint** _Overseer Address_/guard
* **Callback Methods**
1. SiteStatusChanged(message)
#### message payload
```json
{
   "id": "site Id string",
   "name": "site name string",
   "currentStatus": "status string",
   "previousStatus": "status string",
   "message": "reason of status change string"
}
```
2. SiteGuardingException(message)
#### message payload
```json
{
   "id": "site Id string",
   "name": "site name string",
   "currentStatus": "status string",
   "pageTitle": "page title string",
   "pageUri": "page uristring",
   "message": "exception message string"
}
```

