There is now an endpoint to store the Badge ID in the database table. This can be found at:

```
/api/admin/badge/add?key=access_key
```

And takes the following json as a POST request:

```
{ "badge_id" : "banana", "secret" : "monkey" }
```

The badge_id must be unique, and the server will return an error if you try to add a badge with the same ID.

For the `access_key`, set it in your configuration or ask your admin.