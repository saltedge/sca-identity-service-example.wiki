* [...create Deep Link?](#create-deep-link)
* [...create QR code?](#create-qr-code)
* [...create configuration file?](#create-configuration-file)
* [...correctly fit Logo?](#correctly-fit-logo)  
* [...generate ‘authorization_code’?](#generate-authorization_code)
* [...create ‘authorization’?](#create-authorization)
* [...generate ‘title’ and ‘description’?](#generate-title-and-description)
* [...apply Exemptions?](#apply-exemptions)
* [...detect potential fraud?](#detect-potential-fraud)

___

#### ...create Deep Link

Deep Link is structured as following:

```url
authenticator://saltedge.com/connect?configuration=https://www.example.com/configuration
```

`https://www.example.com/configuration` is the link to the configuration data, which has to be replaced by the own specific link. First part is untouchable schema ([API documentation](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/IDENTITY_SERVICE_API.md#deep-link)).

Besides, the Deep Link may contain additional data for instant enrollment, namely `connect_query` ([API documentation](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/IDENTITY_SERVICE_API.md#deep-link)). With this feature, if customer is already authenticated inside Web/Mobile banking app, a personalized Deep Link (QR code) may be provided to the customer, containing `connect_query`. As a result, customer avoids additional authentication step upon enrollment process, if already authenticated.

More information on the Enrollment process can be found [here](https://github.com/saltedge/sca-identity-service-example/wiki/Enrollment-and-Strong-Authentication#enrollment-process).

Creation of a Deep Link is related to the [Authentication Service](https://github.com/saltedge/sca-identity-service-example/wiki/Main-Components#authentication-service)
___

#### ...create QR code

In QR code is encoded the link to the configuration data. For the purpose that any Customer will be able to scan either with Authenticator app or any other side QR code scanning app, the QR code has actually the above mentioned Deep Link encoded inside. In both cases, customer directly accesses enrollment process.

The following Google API can be used to get a perfect QR code image:  
`https://chart.apis.google.com/chart?cht=qr&chs=300x300&chl=www.saltedge.com`  
Replace `www.saltedge.com` with Deep Link to the configuration file, and adjust the size if necessary (e.g. `300x300` > `400x400`).

Creation of a QR code is related to the [Authentication Service](https://github.com/saltedge/sca-identity-service-example/wiki/Main-Components#authentication-service)
___

#### ...create Configuration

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

#### ...correctly fit Logo

Service Provider always represents a Brand name with unique logo. To have this logo displayed correctly in Salt Edge Authenticator app, please use the **square logo (1:1)**. In Salt Edge Authenticator app, it will fit the circle. Scheme below explain what kind of result you will get. 

![Logo builder scheme](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/images/logo_scheme.png)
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

The intent of PSD2 is to make SCA a requirement for all online transactions to mitigate any possible risk. However, exemptions, affected by several rules, may apply. Payment Service Provider have an opportunity to apply the exemption that is most appropriate for the specific type of transaction.

The proposed by RTS exemptions ensure for customers to still enjoy fast shopping experiences, having in place the additional security layer on the larger and/or less frequent payments.

The exemptions are explained by  
[COMMISSION DELEGATED REGULATION (EU) 2018/389 of 27 November 2017, CHAPTER III, “EXEMPTIONS FROM STRONG CUSTOMER AUTHENTICATION”](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32018R0389&from=EN).

<details>
  <summary><b>Exemption "Payment account information"</b></summary>
  
Under “payment account information” are implied the payment account details, payment account balances, transactions executed in the last 90 days.

The access to payment accounts information is granted once for 90 days, after what customer passes Strong Customer Authentication (e.g. after SCA token is provided with an expiration date `today + 90 days`). Each subsequent access to the information is exempted from SCA for this period. If it has already been 90 days since your customer last accessed the payment accounts information, SCA will be applied again to prolong the period for another 90 days.

*Appliance:*  
* Apply SCA on request to grant access to payments accounts information for the next 90 days;
* Apply SCA on request once 90 days period is expired (e.g. token is expired).

___
</details>

<details>
  <summary><b>Exemption "Contactless payments at point of sale"</b></summary>

The contactless electronic payment transactions at point of sale (POS) are exempted from SCA, but partially. This exemption is proposed to keep the positive customer experience for everyday shopping, although expensive purchases have to be authorized.

The exemption is applied only if single transaction does not exceed 50 Euro and the total amount of transactions done does not exceed 150 Euro. There is also a limit to 5 consecutive transactions without SCA from the last successful authentication. PSP needs to track the number of times this exemption has been used and decide when action authorization is required.

*Appliance:*  
* Apply SCA if POS transaction amount is > 50 Euro;
* Apply SCA if POS total spent amount is > 150 Euro, from last successful payment authorization;
* Apply SCA if five POS transactions are already completed with exemption from last successful payment authorization.

___
</details>

<details>
  <summary><b>Exemption "Unattended terminals in road transport and parking"</b></summary>

This exemption is applied when a customer pays on unattended payment terminal for the purpose of paying a transport fare or a parking fee.

*Appliance:*  
* Identify the unattended payment terminal related to transport/parking fees and apply exemption (no SCA).

___
</details>

<details>
  <summary><b>Exemption "Trusted beneficiaries"</b></summary>

Under trusted beneficiaries are implied ”whitelisted merchants & payees” to whom your customers may make money transfers without SCA (exemption applied).

In case the PSP maintains this feature (e.g. in Web/Mobile banking), customers can assign businesses and recipients to a whitelist of “Trusted Beneficiaries”. To add or modify the list, the action should be confirmed with SCA. Whitelisted entities will be exempted from SCA.

This exemption allows customers who regularly make payments at a given business, or regularly make transfers to friend/family member to never worry about SCA from the point when merchant/payee is added as a trusted beneficiary.

*Appliance:*  
* Apply SCA when customer adds or modifies trusted beneficiary;
* Apply exemption (no SCA) when customer makes payment to trusted beneficiary.

___
</details>

<details>
  <summary><b>Exemption "Recurring transactions"</b></summary>

The “recurring” transactions are transactions initiated by the payee (merchant) on behalf of the customer, for example the monthly payments in the form of memberships, subscriptions, installments, etc.

The first recurring transaction has to be set up by customer and authorized with Strong Customer Authentication (customer establishes recurring agreement). Subsequent automatic withdrawals will not require SCA. The sum and merchant of each consecutive recurring transaction must be the same every billing period in order for the transaction to be exempted from SCA.

*Appliance:*  
* Apply SCA to establish recurring agreement;
* Apply exemption (no SCA) on automatic withdrawals, in case amount and payee is same as for the initial transaction.

___
</details>

<details>
  <summary><b>Exemption "Credit transfers between accounts held by the same natural or legal person"</b></summary>

This exemption is applied to “payments to self” also known as “internal transfers”, i.e. when the payer and the payee are the same entity with the same account at the PSP. This type of payment is performed inside the PSP infrastructure and is fully controlled by PSP, which is making it a risk-free transaction.

*Appliance:*  
* Apply exemption (no SCA) for all payment transfers between own accounts.

___
</details>

<details>
  <summary><b>Exemption "Low-value transactions"</b></summary>

The low value payment transactions are the payment transactions initiated remotely (on the internet or through a device that can be used for distance communication), and are exempted from SCA as there is less risk for fraudulent activities to take place when amount is low.

The exemption is applied only if single transaction does not exceed 30 Euro and the total amount of transactions done does not exceed 100 Euro. There is also a limit to 5 consecutive transactions without SCA from the last successful authentication. PSP needs to track the number of times this exemption has been used and decide when action authorization is required.

*Appliance:*  
* Apply SCA if transaction amount is > 30 Euro;
* Apply SCA if total spent amount is > 100 Euro, from last successful payment authorization;
* Apply SCA if five POS transactions are already completed with exemption from last successful payment authorization.

___
</details>

<details>
  <summary><b>Exemption "Secure corporate payment processes and protocols"</b></summary>

Here exemption implies B2B transactions made between two corporations. These are free from SCA when the payment method used, is a payment instrument dedicated to make such B2B payments and is executed in a secure way. The list of exemptions and out-of-score scenarios is extensive and relies heavily on PSP, scheme, and regulatory interpretation. B2B transactions are subject to secure corporate payment processes and protocols, and if there are none, SCA should be applied.

___
</details>

<details>
  <summary><b>Exemption "Transaction risk analysis"</b></summary>

Low-risk transactions — transactions that have been assessed as low risk after the real time transaction risk analysis. To apply this exemption, the PSP should define the fraud rate for the specific transaction to be below the approved threshold, and the transaction value cannot exceed 500 Euro. The thresholds are divided to 2 types - “Remote electronic card-based payments” and “Remote electronic credit transfers”.

*Threshold for remote electronic card-based payments:*  
* 0.13% to exempt transactions below 100 Euro
* 0.06% to exempt transactions below 250 Euro
* 0.01% to exempt transactions below 500 Euro

*Threshold for remote electronic credit transfers:*  
* 0.015% to exempt transactions below 100 Euro
* 0.010% to exempt transactions below 250 Euro
* 0.005% to exempt transactions below 500 Euro

The transactions risk analysis comes with the most complex set of conditions. In order to apply such an exemption, please investigate the details of analysis from Article 18, where are explained the analysis conditions, like customer’s spending/behavioural pattern, unusual device access, authentication fraud, abnormal/high risk location and others.

___
</details>

**Out of SCA scope transactions:** additionally, we would like to describe 2 types of transactions worth mentioning that are out of SCA scope:

<details>
  <summary><b>MOTO Transactions</b></summary>

Mail Order and Telephone Orders (MOTO) transactions are completely exempted from SCA. This type of transaction is not considered as ‘electronic’ payment. Card details collected over the phone/mail fall outside the scope of the SCA. Hence, payments via mail/phone order do not require authorization.

___
</details>

<details>
  <summary><b>“Inter-regional” or “one leg out” transactions</b></summary>

These are the payments where the issuer or the acquirer of the payment card are not based in Europe, resulting in exemption from SCA. This means that executing payments in Europe from non-European shoppers will not be a problem. With card issued in the US, one can simply purchase goods from UK, without action authorization via SCA.

___
</details>

___

#### ...detect potential fraud?

Salt Edge Authentication has a role of authorizing actions initiated by customer. With implementation of additional logic inside Identity Service, service provider receives an answer from the customer. The answer on the `authorization_request` is either “approved” or “denied”. With analysis of the response pattern, service provider might detect some strange and potentially fraudulent behavior. Below is described the potential situation example.

- Customer receives 5 or more authorization_requests for sign in or any other remote action within a certain period of time (e.g. half an hour), and as a result all actions were "denied" by customer. This behavior might be an attack to the customer account authentication page, or similar.

For this response pattern, Salt Edge suggest for service provider to setup the customer responses monitoring/analysis, and to warn/send alert to the anti-fraud system, according to the security policy. Prevention of further attacks potentially might be temporary/permanent blocking the customer from any actions from remote channels.

___