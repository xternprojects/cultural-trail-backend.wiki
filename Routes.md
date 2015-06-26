Routes:

### GET /issues #
Payload:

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
