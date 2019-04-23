### GetBooks (returns a complete list of log books)
* **GET /api/logbooks**

### GetBookMembers (returns a list of all possible book or entries members)
* **GET /api/logbook/members**

### GetBook (gets the specified log book with its entries)
* **GET /api/logbook/{id}**

### GetBookEntry (gets the specific log book entry)
* **GET /api/logbook/{bookId}/entries/{entryId}**

### CreateBook (inserts a new log book)
* **POST /api/logbook**

### CreateEntry (inserts a new log entry to the specified book)
* **POST /api/logbook/{bookId}/entries**

### UpdateBook (updates an existing book)
* **PUT /api/logbook/{id}**

### UpdateEntry (updates an existing entry of the specified book)
* **PUT /api/logbook/{bookId}/entries/{entryId}**

### DeleteBook (deletes an existing book)
* **DELETE /api/logbook/{id}**

### DeleteEntry (deletes an existing entry of the specified book)
* **DELETE /api/logbook/{bookId}/entries/{entryId}**