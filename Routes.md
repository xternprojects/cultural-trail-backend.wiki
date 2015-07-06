<b>Base URL: http://culturaltrail.herokuapp.com</b>

### GET /issues #
You can filter the response using GET parameters. For example, `/issues?open=false` will only send issues that are closed.

<i>Response:</i>

    [
        {
            "name": STRING,
            "description": STRING,
            "location": {
                "lat": NUMBER,
                "long": NUMBER
            },
            "priority": NUMBER,
            "open": BOOLEAN,
            "reportedDate": DATE,
            "resolvedDate": DATE
        },
        ...
    ]

### POST /issue

<i>Request:</i>

    {
        "name": STRING,
        "description": STRING,
        "location": {
            "lat": NUMBER,
            "long": NUMBER
        },
        "priority": NUMBER,
        "open": BOOLEAN,
        "reportedDate": DATE,
        "resolvedDate": DATE
    }

<i>Response:</i>

If successfully created or updated: <b>200 OK</b>
    
Returns successfully created Mongo document:

    {
        __v: 0,
        _id: "5599cc8f81def811001df6a1",
        resolvedDate: null,
        reportedDate: "2015-06-28T17:13:50.957Z",
        open: true,
        priority: 1,
        description: "Issue description",
        name: "Issue name",
        location: {
            long: -86.158,
            lat: 39.791
        }
    }

If failed: <b>400 Bad Request</b>

    {
        "error": STRING
    }