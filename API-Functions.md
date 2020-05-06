Campus Directions run on the HTTP RESTful API for reading data from the DynamoDB tables, _qr_codes_ and _buildings_. More specifically, Campus Directions uses AWS API Gateway and AWS Lambda to call the API functions.

### qr_codes Table 
 
GET /qrs --> RETURNS ALL QRCODES  
  
GET /qr/{id} --> RETURNS SINGLE QRCODE  

POST /qr --> RETURNS POSTED QR. REQUIRES AUTHENTICATION  

### buildings Table  

GET /building --> RETURNS ALL BUILDINGS  

GET /building/{id}  --> RETURNS SINGLE BUILDING  

POST /building --> RETURNS POSTED BUILDING. REQUIRES AUTHENTICATION  
