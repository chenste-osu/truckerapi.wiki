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
