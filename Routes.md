<b>Base URL: http://culturaltrail.herokuapp.com</b>

### GET /issues #
You can filter the response using GET parameters. For example, `/issues?open=false` will only send issues that are closed.

For pagination use the following parameters: `pageSize` and `pageNumber`. For example, `/issues?pageSize=5&pageNumber=2` will retrieve issues 6 through 10 of the given query.

<i>Response:</i>

    [
        {
            "_id": STRING,
            "name": STRING,
            "description": STRING,
            "reportedBy": STRING,
            "picture": URL || null,
            "location": {
                "lat": NUMBER,
                "long": NUMBER
            },
            "priority": NUMBER,
            "open": BOOLEAN,
            "reportedDate": DATE,
            "resolvedDate": DATE || null
        },
        ...
    ]

### POST /issues

<i>JSON Payload:</i>

    {
        "name": STRING,
        "description": STRING,
        "reportedBy": STRING,
        "picture": URL || null,
        "location": {
            "lat": NUMBER,
            "long": NUMBER
        },
        "priority": NUMBER,
        "open": BOOLEAN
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
        reportedBy: "Issue reporter",
        description: "Issue description",
        name: "Issue name",
        picture: image url,
        location: {
            long: -86.158,
            lat: 39.791
        }
    }

If failed: <b>400 Bad Request</b>

    {
        "error": STRING
    }


### PUT /issues

<i>JSON Payload:</i>

    {
        "_id": mongo id,
        "key_to_change": "new_value",
        "another_key_to_change": "new_value",
        ...
    }

<i>Response:</i>

If successfully created or updated: <b>200 OK</b>
    
Returns successfully updated Mongo document:

    {
        __v: 0,
        _id: "5599cc8f81def811001df6a1",
        resolvedDate: Date || null,
        reportedDate: "2015-06-28T17:13:50.957Z",
        open: true || false,
        priority: 1,
        reportedBy: "Issue reporter",
        description: "Issue description",
        name: "Issue name",
        picture: "image url"
        location: {
            long: -86.158,
            lat: 39.791
        }
    }

If failed: <b>400 Bad Request</b>

    {
        "error": STRING
    }


### DELETE /issues
Deletes issues by id. Pass in ids as an array of JSON objects in payload.

<i>JSON Payload:</i>

    [
      {"_id": mongo id},
      {"_id": another id},
      ...
    ]

<i>Response:</i>

If successfully deleted: <b>200 OK</b>

### GET /picture/auth #
Call this route when you are about to upload an image to Cloudinary. If you want to assign a name to the image instead of a random name assigned by Cloudinary, send the request as `/picture/auth?public_id=picture_name`

<i>Response:</i>

    {           
       signature: STRING,
       public_id: STRING || null,
       timestamp: UNIX timestamp,
       api_key: STRING
    }
