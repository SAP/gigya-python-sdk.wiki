# Description  

This document is a practical step-by-step guide for programmers who wish to integrate the SAP Customer Data Cloud from Gigya service into their Python application. Follow the steps [below](https://github.com/SAP/gigya-python-sdk/wiki) to get started, and use the [Library Reference](https://TBD) while implementing.  

This SDK currently supports:  
- Python 2.7.x and 3.x  
- Python 3.x  

# Library Guide  

Follow these steps to integrate this library in your Python application:  

Download the zip file from: Gigya Developer Downloads

The file includes the GSSDK.py and the cacert.pem files. Extract both files to the same location.

[Obtain Gigya's APIKey and Secret key](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416a660e70b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP#loio416a660e70b21014bbc5a10ce4041860__Obtaining_Gigyas_APIKey).

[Import GSSDK.py library into your application](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416a660e70b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP#loio416a660e70b21014bbc5a10ce4041860__Importing_GDDSKpy_Library).

[Log the user in](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416a660e70b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP#loio416a660e70b21014bbc5a10ce4041860__Logging_User_In).

[Use Gigya's API - Send Requests](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416a660e70b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP#loio416a660e70b21014bbc5a10ce4041860__Sending_A_Request).

[Optional: incorporate security measures](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416a660e70b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP#loio416a660e70b21014bbc5a10ce4041860__Optional_Incorporating_Security_Measures).


# Obtaining Gigya's APIKey and Secret key  

Making API calls requires an API Key and a Secret Key which are obtained from the [Site Dashboard](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fconsole.gigya.com)Information published on non-SAP site page on the Gigya website. The Secret Key must be kept secret and never transmitted to an untrusted client or over insecure networks. The API Key and the Secret Key are required parameter in each request (further ahead in this document you will find guidance for [sending requests](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416a660e70b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP#loio416a660e70b21014bbc5a10ce4041860__Sending_A_Request)).  

# Importing the GSSDK.py Library into Your Application  

To get started, you'll need to import Gigya Python SDK to your application:

Copy the GSSDK.py file to your Python application path.

Import the GSSDK.py file into your application:  

```
from GSSDK import *
```  

You should now be able to use the SDK in your project.

# Logging the User in  

The first interaction with Gigya must always be logging in. If the user is not logged in, you cannot access their social profile nor perform social activities, such as setting their status. [Sending requests](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416a660e70b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP#loio416a660e70b21014bbc5a10ce4041860__Sending_A_Request) requires an identified Gigya user (the identification of whom is performed using the UID parameter) with an active session. A user session is created when a user logs in via the Gigya service. Log users in through your client application using our Web SDK methods: [socialize.login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4176b0ef70b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP), [socialize.notifyLogin](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41773d6170b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP), or using our ready made [Social Login UI](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417916f470b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP).  

<img src="https://help.sap.com/doc/8b8d6fffe113457094a17701f63e3d6a/SHIP/en-US/loio40c2081f70b21014bbc5a10ce4041860_LowRes.gif" />  

To learn more about the login process, see [Social Login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4172d0a670b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP).  

# Sending a Request  

After you have logged in the user, you may use the [GSRequest](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41468e6770b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP) class to access the user profile and perform various activities. This is implemented using GSRequest's [send](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41468e6770b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP) method. The following code sends a request to set the current user's status to "I feel great":  

```
# Define the API-Key and Secret key (the keys can be obtained from your site setup page on Gigya's website).
apiKey = "PUT-YOUR-APIKEY-HERE"
secretKey = "PUT-YOUR-SECRET-KEY-HERE"
 
# Step 1 - Defining the request and adding parameters
method = "socialize.setStatus"
params={"uid":"PUT-UID-HERE", "status":"I feel great"}    # Set "uid" to the user's ID, and "status" to "I feel great"
request = GSRequest(apiKey,secretKey,method,params)
 
# Step 2 - Sending the request
response = request.send()
 
# Step 3 - handling the request's response.
if (response.getErrorCode()==0):
    # SUCCESS! response status = OK  
    print "Success in setStatus operation." 
else:
    # Error
    print "Got error on setStatus: " + response.getErrorMessage()
    # You may also log the response: response.getLog()  
```  

# Step 1: Defining the Request and Adding Parameters  

Create a GSRequest instance:  

```
method = "socialize.setStatus"
params={"uid":"PUT-UID-HERE", "status":"I feel great"}    # Set "uid" to the user's ID, and "status" to "I feel great"
request = GSRequest(apiKey,secretKey,method,params)  
```  

The parameters of the GSRequest are:  

- apiKey  
- secretKey  
- method - the Gigya API method to call, including namespace. For example: 'socialize.getUserInfo'. Refer to [REST API reference](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41735f5270b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP) for the list of available methods.  
- params - In this case the uid and status.  

Note: In the [REST API reference](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41735f5270b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP) you may find the list of available Gigya API methods and the list of parameters per each method.  

# Step 2: Sending the Request  

Execute [GSRequest](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41468e6770b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP)'s [send](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41468e6770b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP) method:  

```
response = request.send()  
```  

The method returns a [GSResponse](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146c7ed70b21014bbc5a10ce4041860.html?locale=en-US&state=PRODUCTION&version=SHIP) object, which is handled in the next step.  




















.