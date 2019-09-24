* [...create Deep Link?](#create-deep-link)
* [...create QR code?](#create-qr-code)
* [...create configuration file?](#create-configuration-file)
* [...generate ‘authorization_code’?](#generate-authorization_code)
* [...create ‘authorization’?](#create-authorization)
* [...generate ‘title’ and ‘description’?](#generate-title-and-description)
* [...apply Exemptions?](#apply-exemptions)


___

#### ...create Deep Link

Deep Link is structured as following:

```url
authenticator://saltedge.com/connect?configuration=https://www.example.com/configuration
```

`https://www.example.com/configuration` is the link to the configuration data, which has to be replaced by the own specific link. First part is untouchable schema.

Creation of a Deep Link is related to the [Authentication Service](https://github.com/saltedge/sca-identity-service-example/wiki/Main-Components#authentication-service)
___

#### ...create QR code

In QR code is encoded the link to the configuration data. For the purpose that any Customer will be able to scan either with Authenticator app or any other side QR code scanning app, the QR code has actually the above mentioned Deep Link encoded inside. In both cases, Customer directly accesses enrollment process.

The following Google API can be used to get a perfect QR code image:  
`https://chart.apis.google.com/chart?cht=qr&chs=300x300&chl=www.saltedge.com`  
Replace `www.saltedge.com` with link to the configuration file, and adjust the size if necessary (e.g. `300x300` > `400x400`).

Creation of a QR code is related to the [Authentication Service](https://github.com/saltedge/sca-identity-service-example/wiki/Main-Components#authentication-service)
___

#### ...create configuration file

The following data (as simple JSON) is required to be provided from public resource (e.g. stored in configuration file):
- `connect_url`, ***required*** - Authentication Service connect URL;
- `code`, ***required*** - Service Provider code;
- `name`, ***required*** - Service Provider name;
- `logo_url`, ***optional*** - url to Service Provider logo image;
- `support_email`, ***optional*** - email address of Service Provider Customer Support
- `version`, ***required*** - Identity Service API version.

As a result, example of the configuration file looks as following:

```json
{
  "connect_url": "https://connect.example.com",
  "code": "example_bank",
  "name": "Example Bank",
  "logo_url": "example_bank_logo.png",
  "support_email": "support@example.com",
  "version": "1"
}
```

Creation of a Configuration file is related to the [Authentication Service](https://github.com/saltedge/sca-identity-service-example/wiki/Main-Components#authentication-service)

___

#### ...generate ‘authorization_code’

Service Provider is required to generate an Authorization code for each action which requires SCA. Realization of mechanism to generate Authorization Code has to meet 2 criteria:
- Authorization code is a unique code for each authorization request;
- Authorization code is based on transaction amount and payee details in terms of payment initiation authorization request.

For the generation of Authorization code, Salt Edge suggests using Secure Hash Algorithm (SHA-256) or stronger. In simple words, SHA-256 is one of the cryptographic hash functions which has digest length of 256 bits. Several parameters, concatenated with a vertical bar “|”, processed with a hash function as a result create the Authorization code.

**Below are explained examples of the parameters that are used in the generation of Authorization code:**  

###### For payment:   
`payee_details (dynamic linking parameter) | amount (dynamic linking parameter) | time (datetime parameter) | user_id (basic parameter) | description (basic parameter) | “salt” (random data)`

###### For any other remote action:  
`time (datetime parameter) | user_id (basic parameter) | description (basic parameter) | “salt” (random parameter in the end for security reasons)`

**The pseudocode that we use to generate the Authorization code looks like this:**

`base64(sha256("payee_details | amount | time | user_id | description | salt")))`

As a result, you have a 256-bit hash, which is the desired Authorization code: 
`“AB6C616A0E9049E4ADB30A01C1875DE927C5B98845AB35B53E1370531A41482F”`

Check our ["Authorization code builder example"](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/IDENTITY_SERVICE_API.md#authorization-code-builder-example) from API documentation.

___

#### ...create ‘authorization’

Identity Service is required to create and store until confirmed an ‘authorization’ with data from received from Core banking request, which is ‘authorization_code’, ‘title’, ‘description’, and ‘user_id’. 

As a result, ‘authorization’ looks as following:

```json
{
  "id": "444",
  "connection_id": "333",
  "title": "Create payment",
  "description": "Create payment 111.0 EUR for ...",
  "authorization_code": "123456789",
  "created_at": "2019-01-01T08:00:00Z",
  "expires_at": "2019-01-01T08:05:00Z"
}
```

After what the ‘authorization’ is created, Identity Service sends request to Authentication Service to send notification (through Push Service) about new authorization to the related connection.

Creation of an Authorization is related to the [Identity Service](https://github.com/saltedge/sca-identity-service-example/wiki/Main-Components#identity-service)

___

#### ...generate ‘title’ and ‘description’

Service Provider is required to generate a convenient message which customer will see in Authenticator app when deciding whether to confirm or deny the action.
- Such message contains ‘title’ and ‘description’.
- Any HTML style can be applied for this message.
- For the payment initiation process, customer must be informed at least with ‘payee’ details and ‘amount’, as stated by requirements of dynamic linking.
- Message should contain transparent data, taking into consideration exchange rates, fees, or other details, if applicable.

Generation of Title and Description is related to the [Core banking](https://github.com/saltedge/sca-identity-service-example/wiki/Main-Components#core-banking)

___

#### ...apply Exemptions


___