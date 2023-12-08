# XLP Backend API Documentation

# REST API

The REST API for the XLP Backend.

## Register Account

### Request

`POST /account/register`
``` bash
    curl --location --request POST 'http://localhost:8080/account/register' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "email": "test@email.com",
        "password": "password123",
        "rePassword": "password123",
        "countryCode": "966",
        "phoneNumber": "500000004"
    }'
```
### Response

    HTTP/1.1 201 CREATED
    Date: Thu, 08 Dec 2023 12:36:30 GMT
    Status: 201 CREATED
    Connection: close
    Content-Type: application/json
    Content-Length: 2

    {"uid": "<base64_id>"}

## Verify OTP
### Request

`GET /account/verify-otp/<base64_id>`
``` bash
    curl --location --request GET 'http://localhost:8080/account/verify-otp/<base64_id>' \
    --header 'Content-Type: application/json' 
```
### Response

    HTTP/1.1 200 OK
    Date: Thu, 08 Dec 2023 12:36:30 GMT
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2

    {"userPhoneNumber":"********0104"}


## Verify OTP (Register Account)
### Request

`POST /account/verify-otp/<base64_id>`
``` bash
    curl --location --request POST 'http://localhost:8080/account/verify-otp/<base64_id>' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "code": "123456"
    }'
```
### Response

    HTTP/1.1 200 OK
    Date: Thu, 08 Dec 2023 12:36:30 GMT
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2

    {"message":"OTP confirmed"}

## Activate Account
### Request

`GET /account/activate/<base64_id>/<token>`
``` bash
    curl --location --request GET 'http://localhost:8080/account/activate/<base64_id>/<token>' \
    --header 'Content-Type: application/json' 
```
### Response

    HTTP/1.1 200 OK
    Date: Thu, 08 Dec 2023 12:36:30 GMT
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2

    { message: "Email verified successfully" }

## Account Login

### Request

`POST /account/login`
``` bash
    curl --location --request POST 'http://localhost:8080/account/login' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "email": "test@email.com",
        "password": "password123"
    }'

```
### Response

    HTTP/1.1 200 OK
    Date: Thu, 24 Feb 2011 12:36:30 GMT
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2

    {"uid": "<base64_id>"}

## Verify OTP (Login)
### Request

`POST /account/verify-otp/<base64_id>`
``` bash
    curl --location --request POST 'http://localhost:8080/account/verify-otp/<base64_id>' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "code": "123456"
    }'
```
### Response

    HTTP/1.1 200 OK
    Date: Thu, 08 Dec 2023 12:36:30 GMT
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2

    {"headers":{"access_token":{"token":"<access_token>","options":{"httpOnly":true,"secure":false,"maxAge":1800000}}}}

## Account Logout
### Request

`POST /account/logout`
``` bash
    curl --location --request POST 'http://localhost:8080/account/logout' \
    --header 'Content-Type: application/json' 
```
### Response

    HTTP/1.1 200 OK
    Date: Thu, 24 Feb 2011 12:36:30 GMT
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2

## Check Authorization
### Request

`POST /account/check-authorization`
``` bash
    curl --location --request POST 'http://localhost:8080/account/check-authorization' \
    --header 'Content-Type: application/json' 
```
### Response

    HTTP/1.1 200 OK
    Date: Thu, 24 Feb 2011 12:36:30 GMT
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2

## Get Balance
### Request

`GET /wallet/balance`
``` bash
    curl --location --request POST 'http://localhost:8080/wallet/balance?userId=264151d2-6dcb-4b89-b55d-65b2378e6105' \
    --header 'Content-Type: application/json' \

```
### Response

    HTTP/1.1 200 OK
    Date: Thu, 24 Feb 2011 12:36:30 GMT
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2
    { "useId": "264151d2-6dcb-4b89-b55d-65b2378e6105", "wallet": { "id": "264151d2-6dcb-4b89-b55d-65b2378e6105", "balance": 500}})

## Add Balance

### Request

`POST /wallet/add`
``` bash
    curl --location --request POST 'http://localhost:8080/wallet/add' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "userId": "264151d2-6dcb-4b89-b55d-65b2378e6105",
        "amount": "100"
    }'
```
### Response

    HTTP/1.1 200 OK
    Date: Thu, 24 Feb 2011 12:36:30 GMT
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2
    { "user": "264151d2-6dcb-4b89-b55d-65b2378e6105", "balance": 600, "added_amount": 100 })

## Deduct Balance

### Request

`POST /wallet/deduct`
``` bash
    curl --location --request POST 'http://localhost:8080/wallet/deduct' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "userId": "264151d2-6dcb-4b89-b55d-65b2378e6105",
        "amount": "100"
    }'
```
### Response

    HTTP/1.1 200 OK
    Date: Thu, 24 Feb 2011 12:36:30 GMT
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2
    { "user": "264151d2-6dcb-4b89-b55d-65b2378e6105", "balance": 500, "deducted_balance": 100 })

## Create Gift Card

### Request

`POST /gift-card/create`
``` bash
    curl --location --request POST 'http://localhost:8080/gift-card/create' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "value": 100,        
        "amount": "100"
    }'
```
### Response

    HTTP/1.1 201 CREATED
    Date: Thu, 24 Feb 2011 12:36:30 GMT
    Status: 201 CREATED
    Connection: close
    Content-Type: application/json
    Content-Length: 2
    {"message": "Gift card created"}

## Redeem Gift Card

### Request

`POST /gift-card/redeem`
``` bash
    curl --location --request POST 'http://localhost:8080/gift-card/redeem' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "giftCardNumber": "KSZ73F8HWRG"       
    }'
```
### Response

    HTTP/1.1 201 CREATED
    Date: Thu, 24 Feb 2011 12:36:30 GMT
    Status: 201 CREATED
    Connection: close
    Content-Type: application/json
    Content-Length: 2
    {
        "giftCard": {
            "id": "73a40018-9c0f-43ef-9d08-933583ce56d9",
            "number": "JNU7I7ZJ05HR",
            "value": 100,
            "price": 100,
            "status": "consumed",
            "expiresAt": "2024-11-10T19:25:41.926Z",
            "createdAt": "2023-11-11T19:22:21.287Z",
            "updatedAt": "2023-11-11T19:25:41.926Z"
        }
    }


# References

* [Express JS Documentation ](https://expressjs.com/)
* [Sequelize ORM](https://sequelize.org/docs/v6/)
* [Node JSON Web Token Documentation](https://github.com/auth0/node-jsonwebtoken#readme)
* [JEST (JS Testing Framework) Documentation](https://jestjs.io/docs/getting-started)