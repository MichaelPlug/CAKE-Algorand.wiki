## API Guide
CAKE also has an API to manage its interaction, this section describes its structure and use.

### Requirement
To interact with the API you need to user requests library. So your python script have to import it.  
```python
    import requests 

    #YOUR CODE
```
### Initizialization
The database resetting and the deployment of the contract cannot be done using the API, you have to open your terminal and run in 'CAKE-Algorand/architecture' `sh resetDB.sh` and `sh deploy.sh`. At this point is possible to lunch the API, running `python3 API/api.py`.

The terminal will show the base path to use to interact the API (in the following example it is 'http://127.0.0.1:8888/')

```
root@7e473ad21d74:/CAKE-Algorand/architecture# python3 API/api.py 
 * Serving Flask app 'api' (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://127.0.0.1:8888/ (Press CTRL+C to quit)
```

At this point the API is running, an it's possible interact with it.
To test if api is correctly working you can run this script anche check if the request status is 200.

```python
    import requests

    response = requests.get('http://127.0.0.1:8888/')
```

### Read keys and attribute certification

Using the API it is possible to read the keys of the skm server actors, and assign the desired roles to the actors involved.
It is necessary to define a list with the names of the actors, remember that the name must be the same used inside the env when the address and public key of the actor are specified.
In addition to a list of strings with the actors involved, a dictionary must be defined that associates the roles assigned to the actors involved. Each actor can have multiple roles, and each role can be assigned multiple times.
These two data structures will have to be inserted in a dictionary, with 'actors' and 'roles' as keys respectively, and given as input as in the following example during the request to the api server.

```python
    import requests 

    actors = ['MANUFACTURER', 'SUPPLIER1', 'SUPPLIER2']
    roles = {'MANUFACTURER': ['MANUFACTURER'],
        'SUPPLIER1': ['SUPPLIER', 'ELECTRONICS'],
        'SUPPLIER2': ['SUPPLIER', 'MECHANICS']}

    input = {'actors': actors, 'roles': roles}

    response = requests.post('http://127.0.0.1:8888/certification', json = input)

```
This method return as response the process, to access to this value you can use `response.text`. This value has to be stored on the .env.
At the end of this run, you have to lunch the SDM and SKM servers using `python3 sdm_server.py` and `python3 skm_server.py`.

This request can be splitted in the following three differents request to the api server, like in the following three subsections. For a correct functioning it is necessary to carry out these operations in the proposed order.

#### Read public key

Using the method in the example is possible to ask to server to read the keys of the actors stored in the '.env' files.
It is necessary to construct a list with the names of the actors, and then a insert the list into a dictionary with the key 'actors', like to what was described previously. This dictionary will be input like in the example.
```python
    import requests 

    actors = ['MANUFACTURER', 'SUPPLIER1', 'SUPPLIER2']

    input = {'actors': actors}

    response = requests.post('http://127.0.0.1:8888/certification/readpublickey',
        json = input)

```

#### Read SKM's key

Using the method in the example is possible to ask to server to read the key of the SKM server stored in the '.env'.
This method doen't need any input.

```python
    import requests 

    response = requests.post('http://127.0.0.1:8888/certification/skmpublickey')

```

#### Attribute certification

This method allows you to certify on the blockchain the roles assigned to the actors, whose key has previously been read. A dictionary must be defined that associates the roles assigned to the actors involved. Each actor can have multiple roles, and each role can be assigned multiple times.
This dictonary will have to be inserted in a dictionary, with 'roles' as key, and given as input as in the following example during the request to the api server.

```python
    import requests 

    roles = {'MANUFACTURER': ['MANUFACTURER'],
        'SUPPLIER1': ['SUPPLIER', 'ELECTRONICS'],
         'SUPPLIER2': ['SUPPLIER', 'MECHANICS']}

    input = {'roles': roles}

    response = requests.post('http://127.0.0.1:8888/certification/attributecertification',
        json = input)

```

This method return as response the process, to access to this value you can use `response.text`. This value has to be stored on the .env.
At the end of this run, you have to lunch the SDM and SKM servers using `python3 sdm_server.py` and `python3 skm_server.py`.

### Interaction with SDM 

The python script described in this section allows to send message to the SDM server using the API, allowing to cipher a message.
The following example is an instance of a cipherable message

```json
{
    "ID": "SGML",
    "SortAs": "LMGS",
    "GlossTerm": "Standard Generalized Markup Language",
    "Acronym": "GSML",
    "Abbrev": "ISO 8879:1986",
    "Specs": "928162",
    "Dates": "NOW"
}
```

#### Handshake
To make an handshake it's necessary to build a dictionary with the process instance id corrisponding to the key 'process_id', and to send a post request to 'dataOwner/handshake'.
Note that the process instance id is the only value that will be input from here on using as `int`.

```python
    import requests 

    process_instance_id = 1234567890 #Process id generated after the attribute certification
    
    input = {'process_id' : process_instance_id}

    response = requests.post('http://127.0.0.1:8888/dataOwner/handshake',
        json = input)
```

#### Cipher
If the handshaking operation is completed correctly, you can proceed with the encryption of the message.
You have to build a dictionary, with the described information associated with the following keys:
- `'processe_id'` : the process_id showed at the end of attribute certification
- `'entries'` : a list in which each element is a group of entries of the message to be encrypted which will be associated with the same privacy. These groups are represented by a list of strings, where the strings are associated with the keys of the json file.
- `'policy'` : a string list containing the process_id and the specific policy for the group of entries with the same index in the 'entries' vector. The correct formatting can be seen in the next code example.
- `'message'` : a string generated from reading the json file containg the messago to cipher

```python
    import requests 

    process_instance_id = 1234567890 #Process id generated after the attribute certification
    
    entries = [['ID', 'SortAs', 'GlossTerm'],
        ['Acronym', 'Abbrev'],
        ['Specs', 'Dates', 'GlossTerm']]

    policy = [process_instance_id + ' and (MANUFACTURER or SUPPLIER)',
          process_instance_id + ' and (MANUFACTURER or (SUPPLIER and ELECTRONICS))',
          process_instance_id + ' and (MANUFACTURER or (SUPPLIER and MECHANICS))']

    g = open('your/data.json')

    message_to_send = g.read()

    input = {'process_id': process_instance_id,
        'entries': entries,
        'policy' : policy, 
        'message': message_to_send}

    response = requests.post('http://127.0.0.1:8888/dataOwner/cipher',
        json = input)
```
At the end of this operation it is important to take note of the slice_id and message_id values generated and displayed on the terminal where the sdm server runs.

```
[ACTIVE CONNECTIONS] 1
Handshake successful
slice id: 5375500895703771247
slice id: 17604598720062938551
slice id: 10338915769088273764
message id: 13846106420650213324
```

The slice_id values represent the groups of labels defined in entries, while the message_id is an identifier of the encrypted message.

### Interaction with SKM
This section describes the methods that allow you to interact with the SKM Server, allowing you to make a handshake with the actors, generate a key and have access to encrypted messages.
#### Handshake

Also this time a handshaking is necessary, therefore it is necessary to indicate the address of the reader inside the dictionary given in input using the key 'reader address'. It is also necessary to enter the ID of the message to be decrypted using 'message_id' as key, and the process_id as in the previous step.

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

```

#### Generate Keys

At this point using the same dictionary of the previous step it is possible to generate a key for the reader.

```python
    import requests 

    process_instance_id = 1234567890 #Process id generated after the attribute certification
    message_id = '456'
    reader_address = 'N2C374IRX7HEX2YEQWJBTRSVRHRUV4ZSF76S54WV4COTHRUNYRCI47R3WU'

    input = {'process_id' : process_instance_id,
        'message_id': message_id,
        'reader_address' : reader_address}

    response = requests.post('http://127.0.0.1:8888/client/generateKey',
        json = input)

```

#### Access Data

By adding the value of the slice id corresponding to the portion of the message to be decrypted to the previously defined dictionary, it is finally possible to access it.

```python
    import requests 

    process_instance_id = 1234567890 #Process id generated after the attribute certification
    slice_id = '123'
    message_id = '456'
    reader_address = 'N2C374IRX7HEX2YEQWJBTRSVRHRUV4ZSF76S54WV4COTHRUNYRCI47R3WU'

    input = {'process_id' : process_instance_id,
        'slice_id' : slice_id,
        'message_id': message_id,
        'reader_address' : reader_address}

    response = requests.post('http://127.0.0.1:8888/client/accessData',
        json = input)

```

At this point it will be possible for the reader to make access requests for any slice_id of the message without having to carry out the previous two steps.