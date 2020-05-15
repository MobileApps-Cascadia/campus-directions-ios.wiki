Campus Directions run on the HTTP RESTful API for reading data from the DynamoDB tables, _QR_CODES_ and _BUILDINGS_. More specifically, Campus Directions uses AWS API Gateway and AWS Lambda to call the API functions.

### qr_codes Table 
 
GET /qrs --> RETURNS ALL QRCODES  
  
GET /qr/{id} --> RETURNS SINGLE QRCODE  

### buildings Table  

GET /building --> RETURNS ALL BUILDINGS  

GET /building/{id}  --> RETURNS SINGLE BUILDING  

***

_If you would like access to this API please contact one of the [app developers](https://github.com/MobileApps-Cascadia/campus-directions-ios/graphs/contributors)_.