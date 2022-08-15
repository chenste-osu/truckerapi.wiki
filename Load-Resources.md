# Create a Load
# POST /loads

## Request

This route has no Path Parameters 

| | |
| --- | --- |
| Request Body: | REQUIRED: volume, item, quantity |
| Request Body Format: | application/json |
| Request Headers: | Content-Type: application/json |
| | Accept: application/json |

### Request JSON Attributes 

| Name | Description | Required? |
| --- | --- | --- |
| volume | The volume of the load | Yes |
| item | The item name or description | Yes |
| quantity | Quantity of the items being loaded | Yes |


### Request Body Example 
{

     "volume": 1,
     "item": "apples",
     "quantity": 50,

}

## Response

| | |
| --- | --- |
| Response Body Format: | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 201 Created | |
| Failure | 400 Bad Request | If the request is missing any of the 3 required attributes, or any of the attributes are invalid, the load is not created and 400 status code is returned. |
| Failure | 405 Method Not Allowed | PUT, PATCH, and DEL are not supported at this endpoint. All requests using this method will be rejected. |
| Failure | 406 Not Acceptable | If the request Accept header is not application/json then the request is rejected |
| Failure | 415 Unsupported Media Type | If the request Content-Type header is not application/json then the request is rejected |

### Success Example

**Status: 201 Created**

{

    "volume": 1,
    "item": "apples",
    "quantity": 50,
    "carrier": null,
    "id": 6196328497414144,
    "self": "https://chenste-project.uk.r.appspot.com/loads/6196328497414144"

}

### Failure Examples

**Status: 400 Bad Request – Missing Data**

{

    "Error": "The request object is missing at least one of the required attributes. Request must have volume, item, and quantity attributes"

}

**Status: 400 Bad Request – Invalid Data**

{

    "Error": "The request object has at least one invalid attribute. Only alphanumeric characters are supported for item. Only digits are supported for volume and quantity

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

# Get a Load
# GET /loads/:load_id:

## Request

This route has no Path Parameters 

| | |
| --- | --- |
| Request Body: | REQUIRED: volume, item, quantity |
| Request Body Format: | application/json |
| Request Headers: | Content-Type: application/json |
| | Accept: application/json |