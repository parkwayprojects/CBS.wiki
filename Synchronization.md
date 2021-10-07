### Synchronization

This web service call will be used by CBS to notify the integrating system of payment against an invoice. 
Please note that notifications for the same payment might be sent multiple times, so it is expected that 
you take into consideration the payment ref before effecting changes on your system. There is a 
minimum of 10 retries if we don't get a 200 from you endpoint.

* URL\
https://URL/api/v1/invoice/create

* Method\
`POST`

Property      | Description                                            | Data Format   | Mandatory   |
------------- | -------------------------------------------------------| ------------- | ------------|   
InvoiceNumber     | HMACSHA256 hash of the concatenation of RevenueHeadID | `string` | Y |
PaymentRef     | Identifier of the integrating system on CBS (To be provided) | `string` | Y |
PaymentDate     | Identifier of the integrating system on CBS (To be provided) | `string` | Y |
PaymentRef     | Identifier of the integrating system on CBS (To be provided) | `string` | N |
PaymentRef     | Identifier of the integrating system on CBS (To be provided) | `string` | N |
PaymentRef     | Identifier of the integrating system on CBS (To be provided) | `string` | N |
PaymentRef     | Identifier of the integrating system on CBS (To be provided) | `string` | N |
