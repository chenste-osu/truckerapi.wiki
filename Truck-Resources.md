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
    "self": "https://chenste-project.uk.r.appspot.com/trucks/5650452045627392"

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
| Failure | 406 Not Acceptable | Request rejected if Accept Header does not contain application/json or text/html |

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
    "self": "https://chenste-project.uk.r.appspot.com/trucks/5182803792625664"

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

## Request

This route has no path parameters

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
| Failure | 404 Not Found | If JWT is provided, but does not match any current user then the request is rejected. If no JWT is provided then only public Trucks will be returned. |
| Failure | 406 Not Acceptable | If the request Accept header does not contain application/json then the request is rejected. |

### Success Example

**Status: 200 OK**

{

    "trucks": [
    {
    "loads": [],
    "owner": "auth0|629e9bc249088900681fdf3c",
    "length": 5,
    "type": "crazy truck",
    "id": 5102723456303104,
    "self": "https://chenste-project.uk.r.appspot.com/trucks/5102723456303104",
    "public": true,
    "name": "fillertruck1"
    },
    {
    "owner": "auth0|629e9bc249088900681fdf3c",
    "name": "pubtruck2",
    "type": "new truck",
    "length": 4,
    Page 6 of 23
    "id": 5149887163269120,
    "public": true,
    "loads": [],
    "self": "https://chenste-project.uk.r.appspot.com/trucks/5149887163269120"
    },
    {
    "loads": [],
    "self": "https://chenste-project.uk.r.appspot.com/trucks/5182803792625664",
    "id": 5182803792625664,
    "name": "fillertruck2",
    "owner": "auth0|629e9bc249088900681fdf3c",
    "type": "super crazy truck",
    "public": true,
    "length": 6
    },
    {
    "loads": [],
    "owner": "auth0|629e9bc249088900681fdf3c",
    "length": 1,
    "type": "normal truck",
    "id": 5650452045627392,
    "self": "https://chenste-project.uk.r.appspot.com/trucks/5650452045627392",
    "name": "pubtruck1",
    "public": true
    },
    {
    "id": 5658646574792704,
    "self": "https://chenste-project.uk.r.appspot.com/trucks/5658646574792704",
    "public": false,
    "name": "privtruck1",
    "loads": [],
    "owner": "auth0|629e9bc249088900681fdf3c",
    "length": 2,
    "type": "protected truck"
    }
    ],
    "total_num": 6,
    "next": "https://chenste-project.uk.r.appspot.com/trucks?limit=5&offset=5"

}

### Failure Examples

**Status: 404 Not Found**

{

    "Error": "No owner with this owner ID exists"

}

**Status: 406 Not Acceptable**

{

    "Error": "Request Accept header has a MIME type that is not supported"

}

# Edit a Truck
# PATCH /trucks/:truck_id:

## Request

Path Parameters:

| Name | Description |
| --- | --- |
| truck_id | ID of the truck |

| | |
| --- | --- |
| Request Body: | Required |
| Request Body Format: | application/json |
| Request Headers: | Content-Type: application/json |
| | Accept: application/json |

### Request JSON Attributes

| Name | Description | Required? |
| --- | --- | --- |
| name | The name of the truck | No, but least 1 attribute is required in the body  |
| type | The type of the truck e.g. box truck, big rig, etc. | No, but least 1 attribute is required in the body |
| length | The length of the truck in feet | No, but least 1 attribute is required in the body |
| public | If the truck should be set to private (protected resource) | No, but least 1 attribute is required in the body |

### Request Body Example
{

    "name": "i hate this truck"

}

## Response

| | |
| --- | --- |
| Response Body Format: | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 200 OK | |
| Failure | 400 Bad Request | If the request does not have at least one of the body attributes, the truck is not updated and 400 status code is returned. |
| Failure | 403 Forbidden | Provided JWT does not match the owner of the truck |
| Failure | 404 Not Found | No truck with this truck_id exists |
| Failure | 406 Not Acceptable | Request must have application/json in accept header |
| Failure | 415 Unsupported Media Type | Request must be in application/json format |

### Success Example

**Status: 200 OK**

{

    "name": "i hate this truck",
    "loads": [],
    "type": "super crazy truck",
    "owner": "auth0|629e9bc249088900681fdf3c",
    "length": 6,
    "id": 5182803792625664,
    "self": "https://chenste-project.uk.r.appspot.com/trucks/5182803792625664",
    "public": true

}

### Failure Examples

**Status: 400 Bad Request**

{

    "Error": "The request object is missing at least one of the required attributes"

}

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

**Status: 415 Unsupported Media Type**

{

    "Error": "Request must be in application/json format"

}

# Delete a Truck
# DELETE /trucks/:truck_id:

Note that if you delete a truck, all related loads will update their carrier to None (null).

## Request

Path Parameters

| Name | Description |
| --- | --- |
| truck_id | ID of the truck |

| | |
| --- | --- |
| Request Body: | None |

## Response

| Success | Failure |
| --- | --- |
| No Body | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 204 No Content| |
| Failure | 403 Forbidden | Provided JWT does not match the owner of the truck |
| Failure | 404 Not Found | truck_id does not exist in database |

### Success Example

**Status: 204 No Content**

### Failure Example

**Status: 403 Forbidden**

{

    "Error": "JWT is valid, but the truck is owned by someone else"

}

**Status: 404 Not Found**

{

    "Error": "No truck with this truck_id exists"

}

# Assign Load to a Truck
# PUT /trucks/:truck_id:/loads/:load_id:

Appends the provided load to the Truck's load array. Note that this route is unprotected so a JWT in the Authorization Header is not required

## Request

Path Parameters:

| Name | Description |
| --- | --- |
| truck_id | ID of the truck |
| load_id | ID of the load |

| | |
| --- | --- |
| Request Body: | None |

## Response

| Success | Failure |
| --- | --- |
| No Body | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 204 No Content| |
| Failure | 403 Forbidden | Load is already loaded on. Load must be removed before it can be assigned to a Truck. |
| Failure | 404 Not Found | truck_id does not exist in database |

### Success Example

**Status: 204 No Content**

### Failure Examples

**Status: 403 Forbidden**

{

    "Error": "JWT is valid, but the truck is owned by someone else"

}

**Status: 404 Not Found**

{

    "Error": "No truck with this truck_id exists"

}

# Remove Load from a Truck
# DELETE /trucks/:truck_id:/loads/:load_id:

## Request

Path Parameters:

| Name | Description |
| --- | --- |
| truck_id | ID of the truck |
| load_id | ID of the load |

| | |
| --- | --- |
| Request Body: | None |

## Response

| Success | Failure |
| --- | --- |
| No Body | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 204 No Content| |
| Failure | 403 Forbidden | Load is already loaded on. Load must be removed before it can be assigned to a Truck. |
| Failure | 404 Not Found | truck_id or load_id does not exist in database |

### Success Example

**Status: 204 No Content**

### Failure Example

**Status: 404 Not Found**

{

    "Error": "No truck with this truck_id exists"

}
