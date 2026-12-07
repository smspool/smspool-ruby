# SMSPool::InformationApi

All URIs are relative to *https://api.smspool.net*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**country_retrieve_all**](InformationApi.md#country_retrieve_all) | **GET** /country/retrieve_all | Country list |
| [**pool_retrieve_all**](InformationApi.md#pool_retrieve_all) | **POST** /pool/retrieve_all | Pool list |
| [**pool_retrieve_valid**](InformationApi.md#pool_retrieve_valid) | **POST** /pool/retrieve_valid | Suggested Pools |
| [**request_auto_country**](InformationApi.md#request_auto_country) | **POST** /request/auto_country | Pick the best country for a service |
| [**request_balance**](InformationApi.md#request_balance) | **POST** /request/balance | Balance |
| [**request_success_rate**](InformationApi.md#request_success_rate) | **POST** /request/success_rate | Retrieve country success rates per service |
| [**request_suggested_countries**](InformationApi.md#request_suggested_countries) | **POST** /request/suggested_countries | Suggested Countries |
| [**service_retrieve_all**](InformationApi.md#service_retrieve_all) | **GET** /service/retrieve_all | Service list |


## country_retrieve_all

> Object country_retrieve_all(opts)

Country list

This API endpoint is used to retrieve the full country list for SMSPool requests. It sends an HTTP GET request to the URL `https://api.smspool.net/country/retrieve_all`.

### Examples

```ruby
require 'time'
require 'smspool'

api_instance = SMSPool::InformationApi.new
opts = {
  show_all: 'show_all_example' # String | 
}

begin
  # Country list
  result = api_instance.country_retrieve_all(opts)
  p result
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->country_retrieve_all: #{e}"
end
```

#### Using the country_retrieve_all_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> country_retrieve_all_with_http_info(opts)

```ruby
begin
  # Country list
  data, status_code, headers = api_instance.country_retrieve_all_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->country_retrieve_all_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **show_all** | **String** |  | [optional] |

### Return type

**Object**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## pool_retrieve_all

> Object pool_retrieve_all

Pool list

This API endpoint is used to retrieve a list of our active pools for SMSPool requests. It sends an HTTP POST request to the URL `https://api.smspool.net/pool/retrieve_all`.

### Examples

```ruby
require 'time'
require 'smspool'

api_instance = SMSPool::InformationApi.new

begin
  # Pool list
  result = api_instance.pool_retrieve_all
  p result
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->pool_retrieve_all: #{e}"
end
```

#### Using the pool_retrieve_all_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> pool_retrieve_all_with_http_info

```ruby
begin
  # Pool list
  data, status_code, headers = api_instance.pool_retrieve_all_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->pool_retrieve_all_with_http_info: #{e}"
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


## pool_retrieve_valid

> Object pool_retrieve_valid(service, country, opts)

Suggested Pools

This API endpoint is used to retrieve suggested pools for SMSPool requests. It sends an HTTP POST request to the URL `https://api.smspool.net/pool/retrieve_valid`.  Please use either the service ID, or the service name as service param.

### Examples

```ruby
require 'time'
require 'smspool'

api_instance = SMSPool::InformationApi.new
service = 'service_example' # String | Service retrieved from ''Service list\\\" endpoint
country = 'country_example' # String | Country retrieved from ''Country list\\\" endpoint
opts = {
  web: 'web_example', # String | Return array format
  include_stock: 'include_stock_example' # String | 
}

begin
  # Suggested Pools
  result = api_instance.pool_retrieve_valid(service, country, opts)
  p result
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->pool_retrieve_valid: #{e}"
end
```

#### Using the pool_retrieve_valid_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> pool_retrieve_valid_with_http_info(service, country, opts)

```ruby
begin
  # Suggested Pools
  data, status_code, headers = api_instance.pool_retrieve_valid_with_http_info(service, country, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->pool_retrieve_valid_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **service** | **String** | Service retrieved from &#39;&#39;Service list\\\&quot; endpoint |  |
| **country** | **String** | Country retrieved from &#39;&#39;Country list\\\&quot; endpoint |  |
| **web** | **String** | Return array format | [optional] |
| **include_stock** | **String** |  | [optional] |

### Return type

**Object**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json


## request_auto_country

> Object request_auto_country(service, opts)

Pick the best country for a service

Returns the country SMSPool would order from for this service when you do not want to choose one (the quick order's \"Pick for me\"). It sends an HTTP POST request to the URL `https://api.smspool.net/request/auto_country`.  Every country with stock is scored on its expected success rate, weighed down when little stock backs it, minus a little per dollar, plus a bonus when it matches the country your request's IP resolves to (a local number verifies more often). The IP country is only used for that comparison; it is neither stored nor returned. Ties go to more stock, then the lower price. With `pricing_option=1` the cheapest country within reach of the best score wins instead.  `success_rate` is that expected rate. Where the service has at least 20 recent orders in the country it is the measured rate and `rate_measured` is true. With fewer, it is an estimate that blends those orders (`rate_orders` of them) with how the country does across all services and how the service does elsewhere, and `rate_measured` is false.  Send `auto_country=1` to `/purchase/sms` to order with the same choice in one call.

### Examples

```ruby
require 'time'
require 'smspool'

api_instance = SMSPool::InformationApi.new
service = 'service_example' # String | Service name or service ID which can be retrieved at the /service/retrieve_all endpoint
opts = {
  pricing_option: 56 # Integer | Set to 1 to prefer the cheapest country among those close to the best score; 0 (default) picks purely on the score.
}

begin
  # Pick the best country for a service
  result = api_instance.request_auto_country(service, opts)
  p result
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->request_auto_country: #{e}"
end
```

#### Using the request_auto_country_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> request_auto_country_with_http_info(service, opts)

```ruby
begin
  # Pick the best country for a service
  data, status_code, headers = api_instance.request_auto_country_with_http_info(service, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->request_auto_country_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **service** | **String** | Service name or service ID which can be retrieved at the /service/retrieve_all endpoint |  |
| **pricing_option** | **Integer** | Set to 1 to prefer the cheapest country among those close to the best score; 0 (default) picks purely on the score. | [optional] |

### Return type

**Object**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json


## request_balance

> Object request_balance

Balance

Retrieves your account balance in USD.  ### Request Parameters  Only your API key, sent as a bearer token.  ### Response  A JSON object with a `balance` field: the balance as a string with two decimals, for example `\"5.00\"`.

### Examples

```ruby
require 'time'
require 'smspool'
# setup authorization
SMSPool.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = SMSPool::InformationApi.new

begin
  # Balance
  result = api_instance.request_balance
  p result
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->request_balance: #{e}"
end
```

#### Using the request_balance_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> request_balance_with_http_info

```ruby
begin
  # Balance
  data, status_code, headers = api_instance.request_balance_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->request_balance_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**Object**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## request_success_rate

> Object request_success_rate(service, opts)

Retrieve country success rates per service

This API endpoint is used to retrieve success per country for SMSPool requests. It sends an HTTP POST request to the URL `https://api.smspool.net/request/success_rate`.  Please use either the service ID, or the service name as service param.

### Examples

```ruby
require 'time'
require 'smspool'

api_instance = SMSPool::InformationApi.new
service = 'service_example' # String | Service name or service ID which can be retrieved at the /service/retrieve_all endpoint
opts = {
  country: 'country_example' # String | Country name or country ID which can be retrieved at the /country/retrieve_all endpoint
}

begin
  # Retrieve country success rates per service
  result = api_instance.request_success_rate(service, opts)
  p result
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->request_success_rate: #{e}"
end
```

#### Using the request_success_rate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> request_success_rate_with_http_info(service, opts)

```ruby
begin
  # Retrieve country success rates per service
  data, status_code, headers = api_instance.request_success_rate_with_http_info(service, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->request_success_rate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **service** | **String** | Service name or service ID which can be retrieved at the /service/retrieve_all endpoint |  |
| **country** | **String** | Country name or country ID which can be retrieved at the /country/retrieve_all endpoint | [optional] |

### Return type

**Object**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json


## request_suggested_countries

> Object request_suggested_countries(service)

Suggested Countries

This API endpoint is used to retrieve suggested countries for SMS pool requests. It sends an HTTP POST request to the URL `https://api.smspool.net/request/suggested_countries`.  Please use either the service ID, or the service name as service param.

### Examples

```ruby
require 'time'
require 'smspool'

api_instance = SMSPool::InformationApi.new
service = 'service_example' # String | Service name or service ID which can be retrieved at the /service/retrieve_all endpoint

begin
  # Suggested Countries
  result = api_instance.request_suggested_countries(service)
  p result
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->request_suggested_countries: #{e}"
end
```

#### Using the request_suggested_countries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> request_suggested_countries_with_http_info(service)

```ruby
begin
  # Suggested Countries
  data, status_code, headers = api_instance.request_suggested_countries_with_http_info(service)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->request_suggested_countries_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **service** | **String** | Service name or service ID which can be retrieved at the /service/retrieve_all endpoint |  |

### Return type

**Object**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json


## service_retrieve_all

> Object service_retrieve_all(opts)

Service list

This API endpoint is used to retrieve the full service list for SMSPool requests. It sends an HTTP GET request to the URL `https://api.smspool.net/service/retrieve_all`.

### Examples

```ruby
require 'time'
require 'smspool'

api_instance = SMSPool::InformationApi.new
opts = {
  country: '1' # String | 
}

begin
  # Service list
  result = api_instance.service_retrieve_all(opts)
  p result
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->service_retrieve_all: #{e}"
end
```

#### Using the service_retrieve_all_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> service_retrieve_all_with_http_info(opts)

```ruby
begin
  # Service list
  data, status_code, headers = api_instance.service_retrieve_all_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue SMSPool::ApiError => e
  puts "Error when calling InformationApi->service_retrieve_all_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **country** | **String** |  | [optional] |

### Return type

**Object**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

