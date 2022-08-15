# Get All Owners
# GET /owners

## Request

This route has no Path Parameters 

| | |
| --- | --- |
| Request Body: | None |
| Request Body Format: | None |
| Request Headers: | Accept: application/json |


## Response 

| | |
| --- | --- |
| Response Body Format: | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 200 OK | |
| Failure | 406 Not Acceptable | If the request Accept header does not contain application/json then the request is rejected. |

### Success Example

**Status: 200 OK**

{

    [
        {
            "nickname": "tester1",
            "self": "https://chenste-project.uk.r.appspot.com/userinfo/owners/auth0|629e9bc249088900681fdf3c",
            "name": "tester1@chaos.com",
            "id": "auth0|629e9bc249088900681fdf3c"
        },
        {
            "name": "tester2@chaos.com",
            "nickname": "tester2",
            "self": "https://chenste-project.uk.r.appspot.com/userinfo/owners/auth0|629e9bf04925f7006897249e",
            "id": "auth0|629e9bf04925f7006897249e"
        }
    ]

}

### Failure Example

**Status: 406 Not Acceptable**

{

    "Error": "Request Accept header has a MIME type that is not supported"

}

# Get an Owner
# GET /owners/:owner_id:

## Request

Path Parameters:

| Name | Description |
| --- | --- |
| load_id | ID of the load |

| | |
| --- | --- |
| Request Body: | None |
| Request Headers: | Accept: application/json |

## Response

| | |
| --- | --- |
| Response Body Format: | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 200 OK | |
| Failure | 404 Not Found | No owner with this owner_id exists |
| Failure | 406 Not Acceptable | Request rejected if Accept Header does not contain application/json or text/html |

### Success Example

**Status: 200 OK - JSON**

{

    "name": "tester2@chaos.com",
    "nickname": "tester2",
    "self": "https://chenste-project.uk.r.appspot.com/userinfo/owners/auth0|629e9bf04925f7006897249e"

}

### Failure Examples

**Status: 404 Not Found**

{

    "Error": "No owner with this owner_id exists"

}

**Status: 406 Not Acceptable**

{

    "Error": "Request Accept header has a MIME type that is not supported"

}

