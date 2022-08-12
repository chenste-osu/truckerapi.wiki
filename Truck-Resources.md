# Create a Truck
# POST /trucks

## Request

This route has no Path Parameters 

| | |
| --- | --- |
| Request Body: | REQUIRED: name, type, length, public |
| Request Body Format: | application/json |
| Request Headers: | Content-Type: application/json |
| | Accept: application/json |

### Request JSON Attributes 

| Name | Description | Required? |
| --- | --- | --- |
| name | The name of the truck | Yes |
| type | The type of the truck e.g. box truck, big rig, etc. | Yes |
| length | The length of the truck in feet | Yes |
| public | If the truck should be set to private (protected resource) | Yes |

### Request Body Example 
{

     "name": "pubtruck1",
     "type": "normal truck",
     "length": 1,
     "public": true

}

## Response

| | |
| --- | --- |
| Response Body Format: | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 201 Created | |
| Failure | 400 Bad Request | If the request is missing any of the 3 required attributes, or any of the attributes are invalid, the truck is not created and 400 status code is returned. |
| Failure | 405 Method Not Allowed | PUT, PATCH, and DEL are not supported at this endpoint. All requests using this method will be rejected. |
| Failure | 406 Not Acceptable | If the request Accept header is not application/json then the request is rejected |
| Failure | 415 Unsupported Media Type | If the request Content-Type header is not application/json then the request is rejected |

### Success Example

**Status: 201 Created**

{

    "name": "pubtruck1",
    "type": "normal truck",
    "length": 1,
    "owner": "auth0|629e9bc249088900681fdf3c",
    "public": true,
    "loads": [],
    "id": 5650452045627392,
    "self": "http://localhost:8080/trucks/5650452045627392"

}

### Failure Examples

**Status: 400 Bad Request - Missing Data**

{

    "Error": "The request object is missing at least one of the required attributes. Request must have name, length, type, and public attributes"

}

**Status: 400 Bad Request - Invalid Data**

{

    "Error": "The request object has at least one invalid attribute. Only alphanumeric characters are supported for name and type. Only digits are supported for length. Only booleans are supported for public."

}

**Status: 405 Method Not Accepted**

{

    "Error": "Request method not allowed"

}

**Status: 406 Not Acceptable**

{

    "Error": "Request Accept header has a MIME type that is not supported"

}

**Status: 415 Bad Request**

{

    "Error": "Request must be in application/json format"

}

# Get a Truck
# GET /trucks/:truck_id:

## Request

Path Parameters:

| Name | Description |
| --- | --- |
| truck_id | ID of the truck |

| | |
| --- | --- |
| Request Body: | None |
| Request Headers: | Accept: application/json |
| | Authorization: JWT after logging into Auth0. Only used to read Trucks set to private. |

## Response

| | |
| --- | --- |
| Response Body Format: | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 200 OK | |
| Failure | 403 Forbidden | If Truck is set to private, and a valid JWT is provided but does not match the owner of the truck. If the truck is public, then Authorization is not needed and the truck can always be read. |
| Failure | 404 Not Found | No truck with this truck_id exists |
| Fialure | 406 Not Acceptable | Request rejected if Accept Header does not contain application/json or text/html |

### Success Example

**Status: 200 OK - json**

{

    "owner": "auth0|629e9bc249088900681fdf3c",
    "name": "fillertruck2",
    "length": 6,
    "type": "super crazy truck",
    "id": 5182803792625664,
    "public": true,
    "loads": [],
    "self": "http://localhost:8080/trucks/5182803792625664"

}

### Failure Examples

**Status: 403 Forbidden**

{

    "Error": "JWT is valid, but the truck is owned by someone else"

}

**Status: 404 Not Found**

{

    "Error": "No truck with this truck_id exists"

}

**Status: 406 Not Acceptable**

{

    "Error": "Request Accept header has a MIME type that is not supported"

}

# Get All Trucks
# GET /trucks
