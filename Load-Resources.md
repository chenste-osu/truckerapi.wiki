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
| Failure | 404 Not Found | No truck with this truck_id exists |
| Failure | 406 Not Acceptable | Request rejected if Accept Header does not contain application/json or text/html |

### Success Example

**Status: 200 OK - JSON**

{

    "quantity": 1,
    "volume": 1,
    "item": "apples",
    "carrier": null,
    "self": "https://chenste-project.uk.r.appspot.com/6196328497414144",
    "id": 6196328497414144

}

### Failure Examples

**Status: 404 Not Found**

{

    "Error": "No load with this load_id exists"

}

**Status: 406 Not Acceptable**

{

    "Error": "Request Accept header has a MIME type that is not supported"

}

# Get All Loads
# GET /loads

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

    "loads": [
    {
        "volume": 4,
        "quantity": 4,
        "id": 5104575795167232,
        "item": "watermelon",
        "carrier": null,
        "self": "https://chenste-project.uk.r.appspot.com/5104575795167232"
    },
    {
        "volume": 3,
        "id": 5180720062398464,
        "item": "oranges",
        "carrier": null,
        "quantity": 3,
        "self": "https://chenste-project.uk.r.appspot.com/5180720062398464"
    },
    {
        "item": "bananas",
        "quantity": 2,
        "carrier": null,
        "self": "http://localhost:8080/loads/5667525748588544",
        "id": 5667525748588544,
        "volume": 2
    },
    {
        "quantity": 5,
        "volume": 5,
        "item": "kiwi",
        "carrier": null,
        "id": 5723707007827968,
        "self": "https://chenste-project.uk.r.appspot.com/5723707007827968"
    },
    {
        "self": "https://chenste-project.uk.r.appspot.com/5738709764800512",
        "volume": 6,
        "id": 5738709764800512,
        "item": "berries",
        "quantity": 6,
        "carrier": null
    }
    ],
    "total_num": 6,
    "next": "https://chenste-project.uk.r.appspot.com/loads?limit=5&offset=5"

}

### Failure Examples

**Status: 406 Not Acceptable**

{

    "Error": "Request Accept header has a MIME type that is not supported"

}

# Edit a Load
# PATCH /loads/:load_id:

Path Parameters:

| Name | Description |
| --- | --- |
| load_id | ID of the load |

| | |
| --- | --- |
| Request Body: | Required |
| Request Body Format: | application/json |
| Request Headers: | Accept: application/json |
| | Content-Type: application/json |

### Request JSON Attributes 

| Name | Description | Required? |
| --- | --- | --- |
| volume | The volume of the load | At least 1 of these 3 properties is required |
| item | The item name or description | At least 1 of these 3 properties is required |
| quantity | Quantity of the items being loaded | At least 1 of these 3 properties is required |

## Response

| | |
| --- | --- |
| Response Body Format: | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 200 OK | |
| Failure | 400 Bad Request | If the request does not have at least one of the body attributes, the load is not updated and 400 status code is returned. |
| Failure | 404 Not Found | No truck with this load_id exists |
| Failure | 406 Not Acceptable | Request must have application/json in accept header |
| Failure | 415 Unsupported Media Type | Request must be in application/json format |

### Success Example

Status: 200 OK

{

    "id": 6196328497414144,
    "carrier": null,
    "self": "http://localhost:8080/loads/6196328497414144",
    "volume": 1,
    "item": "dragon fruit",
    "quantity": 1

}

### Failure Examples

Status: 400 Bad Request

{

    "Error": "The request object is missing at least one of the required attributes. Request must have volume, item, and quantity attributes"

}

Status: 404 Not Found

{

    "Error": "No load with this load_id exists"

}

Status: 406 Not Acceptable

{

    "Error": "Request Accept header has a MIME type that is not supported"

}

Status: 415 Unsupported Media Type

{

    "Error": "Request must be in application/json format"

}

# Delete a Load
# DELETE /loads/:load_id:

Note that if you delete a load, the load will also be removed from the carrier it was previously on.

Path Parameters:

| Name | Description |
| --- | --- |
| load_id | ID of the load |

| | |
| --- | --- |
| Request Body: | None |

## Response 

Response Body Format

| Success | Failure |
| --- | --- |
| No Body | application/json |

| Outcome | Status Code | Notes |
| --- | --- | --- |
| Success | 200 OK | |
| Failure | 404 Not Found | load_id does not exist in the database |

### Success Example

**Status: 204 No Content**

### Failure Example

**Status: 404 Not Found**

{

    "Error": "No load with this load_id exists"

}

