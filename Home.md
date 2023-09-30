# XLP Backend API Documentation

# REST API

The REST API for the XLP Backend.

## Register Account

### Request

`POST /account/register`
``` bash
    curl --location --request POST 'http://localhost:8080/account/register' \
    --header 'Content-Type: application/json' \
    --header 'Cookie: access_token={{access_token}} \
    --data-raw '{
        "email": "test@email.com",
        "password": "password123",
        "phoneNumber": "500000001"
    }'
```
### Response

    HTTP/1.1 201 CREATED
    Date: Thu, 24 Feb 2011 12:36:30 GMT
    Status: 201 CREATED
    Connection: close
    Content-Type: application/json
    Content-Length: 2

    {"user":{"id":"264151d2-6dcb-4b89-b55d-65b2378e6105","email":"test@email.com"}}
