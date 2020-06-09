# Prerequisites
### Assuming you are installing on a MacOS device
1. Download latest version of XCode: [https://apps.apple.com/us/app/xcode/id497799835?mt=12](https://apps.apple.com/us/app/xcode/id497799835?mt=12)
2. Download Python & PIP: [https://www.python.org/downloads/mac-osx/](https://www.python.org/downloads/mac-osx/) 
3. Install Node.js and npm: [https://nodejs.org/en/download/](https://nodejs.org/en/download/)   
4. Signup for a Free AWS Account    
    Signup for AWS Student account (comes with $100 free credit): [https://www.awseducate.com/Registration#APP_TYPE](https://www.awseducate.com/Registration#APP_TYPE)  
  ![AWS Educate](https://www.awseducate.com/signin/resource/1578578722000/AWSEd_Resource/img/logo-aws-educate.jpg)  
  Signup for AWS Account: [https://aws.amazon.com/](https://aws.amazon.com/)    
  ![AWS Signup ](https://d33wubrfki0l68.cloudfront.net/95863dd1718f385fa8e563fcfbf969008c53129b/42dc3/assets/create-an-aws-account.png)
5. Create a AWS IAM user: [Follow these instructions](https://serverless-stack.com/chapters/create-an-iam-user.html)  
  (note: If you signed up the AWS educate account your IAM Access Key ID and Secret Access Key can be found by clicking on **Account Details**, then click **Show**)    
![AWS Educate](https://github.com/MobileApps-Cascadia/campus-directions-ios/blob/geolocation-services/assets/aws-educate.png)   
  ![AWS CLI](https://github.com/MobileApps-Cascadia/campus-directions-ios/blob/geolocation-services/assets/aws-cli.png)
6. Setup the AWS Command Line (CLI) using the Access Key ID and Secret access key from Step 4:  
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
# Setup API

