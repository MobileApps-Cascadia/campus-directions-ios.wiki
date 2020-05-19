Campus Directions run on the HTTP RESTful API for reading data from the DynamoDB tables, _QR_CODES_ and _BUILDINGS_. More specifically, Campus Directions uses AWS API Gateway and AWS Lambda to call the API functions.

### QR_CODES Table 
 
GET /qr --> RETURNS ALL QRCODES  
  
GET /qr/{id} --> RETURNS SINGLE QRCODE  

### BUILDINGS Table  

GET /building --> RETURNS ALL BUILDINGS  

GET /building/{id}  --> RETURNS SINGLE BUILDING    
  
  
  
<br>
  
(_Note: If you would like access to this API please [contact](https://github.com/MobileApps-Cascadia/campus-directions-ios/graphs/contributors) one of the app developers_).

***

