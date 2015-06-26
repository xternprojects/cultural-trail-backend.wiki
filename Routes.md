<b>Base URL: http://culturaltrail.herokuapp.com</b>

### GET /issues #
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

    { } (empty payload)

If failed: <b>400 Bad Request</b>

    {
        "error": STRING
    }