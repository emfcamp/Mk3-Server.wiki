The main endpoint is at:

```
/api/apps
```

This will list you all app categories, and provide a link to the apps file listing:

```
{  
  "all":[  
    {  
      "description":"Some App",
      "user":"test",
      "link":"http://localhost:3000/api/app/test/some-app",
      "name":"Some-App"
    },
    {  
      "link":"http://localhost:3000/api/app/test/boop",
      "name":"boop",
      "user":"test",
      "description":"beep boop"
    },
    {  
      "description":"Some new App",
      "name":"New-App",
      "link":"http://localhost:3000/api/app/tbsliver/new-app",
      "user":"TBSliver"
    }
  ]
}
```

The endpoint would come out something like this (for `http://localhost:3000/api/app/test/boop`):

```
{  
  "user":"test",
  "name":"boop",
  "files":[  
    {  
      "hash":"some hash",
      "file":"test.py",
      "link":"http://localhost:3000/app/test/boop/4/get/file/test.py"
    }
  ],
  "description":""
}
```

Linking to the latest version of the application files.