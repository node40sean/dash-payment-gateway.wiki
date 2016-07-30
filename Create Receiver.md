**Endpoint:** `http://localhost:9001/createReceiver`

**Method:** `POST`

### Body (Sample)

    {
        "currency": "USD",
        "amount": 20.10,
        "email": "foo@node40.com",
        "description": "3 Month Subscription"
    }

### Response - Success

    {
      "receiver_id": "kR5H7mjkydWPnWDNbpNxTykGOG9e5Hbn",
      "username": "foo@node40.com",
      "dash_payment_address": "test-address",
      "amount_fiat": 20.1,
      "type_fiat": "USD",
      "base_fiat": 9.5,
      "amount_duffs": "211578947",
      "description": "3 Month Subscription"
    }

The `receiver_id` is used by the client to match a payments received to a payment request.

The `amount_duffs` value is the calculated duffs needed to satisfy payment. Multiple by 100000000 (1 followed by eight zeros) for the Dash equivelent.

The `base_fiat` value is the  value of 1 Dash in the supplied `type_fiat`. In the example above, 1 Dash was valued at USD 9.50 at the time of the request. 

## Test with cURL

Run the following command from a terminal to test this endpoint.

    curl -X POST -H "Content-Type: application/json" -H "Cache-Control: no-cache" -d '{
        "currency": "USD",
        "amount": 20.10,
        "email": "foo@node40.com",
        "description": "3 Month Subscription"
    }' "http://localhost:9001/createReceiver"