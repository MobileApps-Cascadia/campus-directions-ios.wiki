# Prerequisites
**Assuming you are installing on a MacOS device**  
* Download & install latest version of XCode: [https://apps.apple.com/us/app/xcode/id497799835?mt=12](https://apps.apple.com/us/app/xcode/id497799835?mt=12)
* Download & install Python & PIP: [https://www.python.org/downloads/mac-osx/](https://www.python.org/downloads/mac-osx/)  
* Download & Install Node.js and npm: [https://nodejs.org/en/download/](https://nodejs.org/en/download/)     
# Set up your AWS Account   
## Create a AWS account      
* Signup for AWS Student account (comes with $100 free credit): [https://www.awseducate.com/Registration#APP_TYPE](https://www.awseducate.com/Registration#APP_TYPE)   
Or  
* Signup for a free AWS Account: [https://aws.amazon.com/](https://aws.amazon.com/)    
## Create a IAM user   
[Follow these instructions](https://serverless-stack.com/chapters/create-an-iam-user.html)    
(**Note**: If you signed up for the AWS educate account your IAM Access Key ID and Secret Access Key can be found by clicking on **Account Details**, then click **Show**. As shown below)    
![AWS Educate](https://github.com/MobileApps-Cascadia/campus-directions-ios/blob/geolocation-services/assets/aws-educate.png)   
  ![AWS CLI](https://github.com/MobileApps-Cascadia/campus-directions-ios/blob/geolocation-services/assets/aws-cli.png)
## Install the AWS Command Line (CLI)    
   using Pip you can install the AWS CLI (on Linux, macOS, or Unix) by running:  
   `$ sudo pip install awscli`     
   Or using Homebrew on macOS:  
   `$ brew install awscli` 
### Add your Access Key to AWS CLI
   It should look something like this:  
    * Access key ID **AKIAIOSFODNN7EXAMPLE**  
    * Secret access key **wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY**  
   Simply run the following with your Secret Key ID and your Access Key:  
   `$ aws configure`  
   You can leave the Default region name and Default output format the way they are.  
# Set up the Serverless backend
## Create the DynamoDB tables
* Sign in to your AWS console and select **DynamoDB** from the list of services.  
![](https://d33wubrfki0l68.cloudfront.net/d671288f5fbc3cf9d1956ead460e5ad3136c0d6e/5f794/assets/dynamodb/select-dynamodb-service.png)  
* Select **Create table**.  
 