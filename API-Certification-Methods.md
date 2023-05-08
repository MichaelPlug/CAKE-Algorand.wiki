# API Certification Methods

## POST /certification/

### URL
`/certification/`

#### Method
`POST`

This method is used to certify the actors involved in a given process. It requires a list of actors and their associated roles, which are sent in the request body in JSON format.

### Request Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| actors | list | Yes | A list of actors involved in the process |
| roles | dict | Yes | A dictionary containing the roles associated with each actor |

### Response Parameters

| Name | Type | Description |
|------|------|-------------|
| process_instance_id | str | The ID of the certification process instance |
| status | int | The status code of the response (200 if successful) |

### Example Request

```
POST /certification/
Content-Type: application/json

{
    "actors": ["Alice", "Bob"],
    "roles": {
        "Alice": ["Manager"],
        "Bob": ["Employee"]
    }
}
```

### Example Response

```
HTTP/1.1 200 OK
Content-Type: text/plain

"abc123"
``` 

In this example, the `certification()` method takes a POST request to the `/certification/` endpoint. It reads the actors and roles from the request body and passes them to the `Certifier.certify()` method to certify the actors. The method returns the process instance ID of the certification process and a status code of 200 if successful.

## Method: POST /certification/readpublickey/

### URL
`/certification/readpublickey`

#### Method
`POST`

This method is used to read the public keys of actors involved in a given process. It requires a list containing the actors' names, which is sent in the request body in JSON format.

### Request Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| actors | list | Yes | A list containing the names of actors |

### Response Parameters

| Name | Type | Description |
|------|------|-------------|
| status | int | The status code of the response (200 if successful) |

### Example Request

```
POST /certification/readpublickey/
Content-Type: application/json

{
    "actors": ["Alice", "Bob"]
}
```

### Example Response

```
HTTP/1.1 200 OK
Content-Type: text/plain

"Public keys read"
``` 

In this example, the `read_public_key()` method takes a POST request to the `/certification/readpublickey/` endpoint. It reads the actors' names from the request body and passes them to the `Certifier.read_public_key()` method to read the public keys of actors. The method returns a status code of 200 if successful.

## Method: GET/POST /certification/skmpublickey/

### URL
`/certification/skmpublickey`

#### Method
`POST`

This method is used to read the public key of the SKM (Secure Key Manager). It does not require any parameters.

### Response Parameters

| Name | Type | Description |
|------|------|-------------|
| status | int | The status code of the response (200 if successful) |

### Example Request

```
GET /certification/skmpublickey/
```

### Example Response

```
HTTP/1.1 200 OK
Content-Type: text/plain

"SKM public key read"
``` 

In this example, the `skm_public_key()` method takes a GET/POST request to the `/certification/skmpublickey/` endpoint. It calls the `Certifier.skm_public_key()` method to read the public key of the SKM. The method returns a status code of 200 if successful.

We hope this documentation helps you understand how to use these methods in your applications. If you have any questions or feedback, please let us know!

## Method: POST /certification/attributecertification/

### URL
`/certification/attributecertification/`

#### Method
`POST`
This method is used to certify the attributes of actors involved in a given process. It requires a dictionary containing the roles associated with each actor, which is sent in the request body in JSON format.

### Request Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| roles | dict | Yes | A dictionary containing the roles associated with each actor |

### Response Parameters

| Name | Type | Description |
|------|------|-------------|
| process_instance_id | str | The ID of the certification process instance |
| status | int | The status code of the response (200 if successful) |

### Example Request

```
POST /certification/attributecertification/
Content-Type: application/json

{
    "roles": {
        "Alice": ["Manager", "Administrator"],
        "Bob": ["Employee"]
    }
}
```

### Example Response

```
HTTP/1.1 200 OK
Content-Type: text/plain

"abc123"
``` 

In this example, the `attribute_certification()` method takes a POST request to the `/certification/attributecertification/` endpoint. It reads the roles from the request body and passes them to the `Certifier.attribute_certification()` method to certify the attributes of actors. The method returns the process instance ID of the certification process and a status code of 200 if successful.