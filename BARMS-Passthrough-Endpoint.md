There is a BARMS Passthrough endpoint (For the badge to pass data to a monitoring service on Azure). The endpoint is:

```
/api/barms
```

The endpoint will accept a JSON or Form style post request. Any data sent to this will be passed through to the configured endpoint, as well as being returned in the response JSON `data` object:

```
{
  "data": {
    "random_word": "monkey",
    "other_word": "banana"
  },
  "success": true,
  "message": "Data Recieved"
}
```