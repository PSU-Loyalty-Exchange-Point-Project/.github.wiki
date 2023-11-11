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

    {"access_token":{"token":"<access_token>","tokenOptions":{"httpOnly":true,"secure":false,"maxAge":2592000000}}}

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
    {"message": "Gift card created"}


# References

* [Express JS Documentation ](https://expressjs.com/)
* [Sequelize ORM](https://sequelize.org/docs/v6/)
* [Node JSON Web Token Documentation](https://github.com/auth0/node-jsonwebtoken#readme)
* [JEST (JS Testing Framework) Documentation](https://jestjs.io/docs/getting-started)