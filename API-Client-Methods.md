 ## Request from Client to SKM Server

## POST /client/handshake/
This API endpoint is responsible for sending a request to the SKM server to make a handshake with the reader. The handshake process is important to establish trust between the client and the SKM server.

#### Parameters
| Parameter      | Type    | Required | Description                                                                                                            |
|----------------|---------|----------|------------------------------------------------------------------------------------------------------------------------|
| `reader_address` | String | Yes      | The address of the reader to establish the handshake with.                                                            |
| `message_id`     | String | Yes      | The ID of the message.                                                                                                 |
| `process_id`     | String | Yes      | The ID of the process instance.                                                                                        |

### Response Parameters

| Name | Type | Description |
|------|------|-------------|
| status | int | The status code of the response (200 if successful)|

#### Example
```python
import requests 

process_instance_id = 1234567890 #Process id generated after the attribute certification
message_id = '13846106420650213324' 
reader_address = 'N2C374IRX7HEX2YEQWJBTRSVRHRUV4ZSF76S54WV4COTHRUNYRCI47R3WU'

input = {'process_id' : process_instance_id,
    'message_id': message_id,
    'reader_address' : reader_address}

response = requests.post('http://127.0.0.1:8888/client/handshake',
    json = input)

if response.status_code == 200:
    print("Handshake successful")
else:
    print("Handshake failed with status code:", response.status_code)
```


## POST /client/generateKey/

The `/client/generateKey/` endpoint of this API sends a request to the SKM server to generate a key for the reader. The key is generated only if the handshake is completed. The function accepts a JSON payload with the following parameters:

| Parameter         | Type   | Description                                                     |
| ----------------- | ------ | --------------------------------------------------------------- |
| `reader_address`  | String | The address of the reader that the key is generated for.        |
| `message_id`      | String | The ID of the message.                                          |
| `process_id`      | String | The ID of the process (process instance ID).                    |

The function returns a string with the status of the request, and an HTTP status code:

### Response Parameters

| Name | Type | Description |
|------|------|-------------|
| status | int | The status code of the response (200 if successful)|

Example request:

```
POST /client/generateKey/

{
    "reader_address": "192.168.0.1",
    "message_id": "1234",
    "process_id": "5678"
}
```

Example response:

```
200 OK
Key generated
```

Sure, here is the documentation for the API:

## SKM Server API - accessData

The `/client/accessData/` endpoint is used to request the SKM Server to access data from the reader.

### Request Parameters

The request must be sent using the HTTP `POST` method with a JSON payload containing the following parameters:

| Parameter | Type   | Description                                                                       |
| --------- | ------ | --------------------------------------------------------------------------------- |
| reader_address | string | The address of the reader from which data is to be accessed |
| message_id | string | The unique identifier of the message |
| slice_id | string | The ID of the slice |
| process_id | string | The ID of the process (process_instance_id) |

### Response Parameters

| Name | Type | Description |
|------|------|-------------|
| status | int | The status code of the response (200 if successful)|
### Example Request

```json
{
    "reader_address": "192.168.0.2",
    "message_id": "abc123",
    "slice_id": "slice_01",
    "process_id": "process_001"
}
```

### Example Response

```
Data accessed
```