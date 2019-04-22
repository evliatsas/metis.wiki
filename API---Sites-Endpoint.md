### GetSites (returns a complete list of guarded sites DTO)
* **GET /api/sites**
* return
```json
[
  {
    "id": "5cba5b8d5015d5e57dd534c2",
    "name": "Δήμος Αργυρούπολης",
    "status": "Ok",
    "latitude": 37.9091972,
    "longitude": 23.7491548,
    "pages": [
      {
        "name": "Δήμος Ελληνικού - Αργυρούπολης",
        "uri": "https://www.elliniko-argyroupoli.gr/",
        "status": "Ok",
        "guard": "Running"
      }
    ]
  },
  {
    "id": "5cbc9f365015d5e57de910f1",
    "name": "Δήμος Παπάγου Χολαργού",
    "status": "Alarm",
    "latitude": 37.9920825,
    "longitude": 23.7966356,
    "pages": [
      {
        "name": "Δήμος Παπάγου Χολαργού",
        "uri": "https://www.dpapxol.gov.gr/",
        "status": "Alarm",
        "guard": "Running"
      }
    ]
  }
]
```
### StartSiteGuard (starts guarding the site with the specific id)
* **GET /api/sites/{id}/start**
* return Ok 200
* return bad request 400
```json
{
  "Message": "Το Site {id} που ζητήσατε δεν παρακολουθείται."
}
```
### StopSiteGuard (stops guarding the site with the specific id)
* **GET /api/sites/{id}/stop**
* return Ok 200
* return bad request 400
```json
{
  "Message": "Το Site {id} που ζητήσατε δεν παρακολουθείται."
}
```
### RefreshSiteGuard (refreshes the site page images, resets the status to Ok and restarts the site guard)
* **GET /api/sites/{id}/refresh**
* return Ok 200
* return bad request 400
```json
{
  "Message": "Το Site {id} που ζητήσατε δεν παρακολουθείται."
}
```
### StartSiteMaintenance (stops guarding the site with the specific id and sets its status to Maintenance)
* **GET /api/sites/{id}/maintenance/start**
* return Ok 200
* return bad request 400
```json
{
  "Message": "Το Site {id} που ζητήσατε δεν παρακολουθείται."
}
```
### StopSiteMaintenance (refreshes the site page images, sets the status from to Maintenance to Ok and starts the site guard)
* **GET /api/sites/{id}/maintenance/stop**
* return Ok 200
* return bad request 400
```json
{
  "Message": "Το Site {id} που ζητήσατε δεν παρακολουθείται."
}
```