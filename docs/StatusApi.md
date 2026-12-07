# SMSPool::StatusApi

All URIs are relative to *https://api.smspool.net*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**up**](StatusApi.md#up) | **GET** /up | Health check |


## up

> Object up

Health check

For uptime monitors. Needs no API key. `db` and `cache` say whether the database and the cache answered; `status` is `ok` when both did. The result is refreshed every few seconds.

### Examples

```ruby
require 'time'
require 'smspool'

api_instance = SMSPool::StatusApi.new

begin
  # Health check
  result = api_instance.up
  p result
rescue SMSPool::ApiError => e
  puts "Error when calling StatusApi->up: #{e}"
end
```

#### Using the up_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> up_with_http_info

```ruby
begin
  # Health check
  data, status_code, headers = api_instance.up_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue SMSPool::ApiError => e
  puts "Error when calling StatusApi->up_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**Object**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

