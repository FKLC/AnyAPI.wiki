# Getting started

## Making requests
Due that class is not using any hard coded method you can call all methods but you have to follow some rules.
* You have to put double underscores (`__`) instead of slashes (`/`)
* You have to put HTTP method at the end with three underscores (`___get`)

#### Method Arguments
* `params`: `GET` method parameters
* `headers`: HTTP headers
* `data`: `POST` `PUT` `PATCH` `DELETE` methods data
* `json`: `POST` `PUT` `PATCH` `DELETE` methods json
* `auth`: [requests](https://github.com/requests/requests) library supported auth methods
* `url`: URL to make request (Not recommend)

#### Examples 
`GET` request to https://httpbin.org/anything/endpoint
```python
from anyapi import AnyAPI

base_url = 'https://httpbin.org'
api = AnyAPI(base_url)
api.anything__endpoint___get()
```

***

`POST` request to https://httpbin.org/anything/endpoint with data
```python
from anyapi import AnyAPI

base_url = 'https://httpbin.org'
api = AnyAPI(base_url)
api.anything__endpoint___post(data={'username': 'FKLC', 'password': 'password'})
```