This is the technical writing portfolio of Adhra.

# Sample stripe API documentation.
## Introduction
-> What is Stripe? What is this API all about?
...Use this url to connect the API.
Dont forget to register before using the API.

## How to authenticate to the stripe API.
follow the steps given below. 
stripe API supports following types of APIs.
-bearer token
for example

##request and responses of the stripe API
request
response

##functionality
what you can do with this particular API
As a developer you can use this API to check balance, bounces etc.

###Balance
See the status of any credit card using balance.
GET operation allows you with this request.
End point for this operation:

`{{baseUrl}}/v1/balance`

Response will return standard code:
Response Code `200: OK`
`code 400 : Bad Request`

`{ "object": "balance", "available": [ { "amount": 0, "currency": "inr", "source_types": { "card": 0 } } ], "livemode": false, "pending": [ { "amount": 0, "currency": "inr", "source_types": { "card": 0 } } ] }`

### Responses
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ]
}

#### Parameters
parameter 1: scenario; type; example..





