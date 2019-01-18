## What is Filters?
Filters helps you to modify request, raise errors or log requests

## What filters are avaible?
* `filter_params`: Runs before request
* `filter_headers`: Runs before request
* `filter_data`: Runs before request
* `filter_json`: Runs before request
* `filter_response`: Runs after request

#### Examples
Setting one time password as header
```python
from anyapi import AnyAPI
import pyotp


totp = pyotp.TOTP('base32secret3232')

def set_one_time_password_as_header(headers, **kwargs):
    
    return {**headers, 'otp': totp.now()}


api = AnyAPI('https://httpbin.org')
api.filter_headers.append(set_date_as_header)

print(api.anything__endpoint___get().json())

# output
{
   'args': {},
   'data': '',
   'files': {},
   'form': {},
   'headers': {
      'Accept-Encoding': 'identity',
      'Connection': 'close',
      'Host': 'httpbin.org',
      'Otp': '492039'
   },
   'json': None,
   'method': 'GET',
   'origin': 'XX.XX.XX.XX',
   'url': 'https://httpbin.org/anything/endpoint'
}
```