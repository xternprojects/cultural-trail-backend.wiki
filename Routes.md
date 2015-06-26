### GET /issues #
Response:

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
        }
    ]

### POST /issue

Request:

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

Response:

If successfully created or updated: <b>200 OK</b>

    { } (empty payload)

If failed: <b>400 Bad Request</b>

    {
        "error": STRING
    }