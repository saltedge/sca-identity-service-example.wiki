**In this section are covered 2 essential flows of Salt Edge SCA solution:**  
- [Enrollment process](#enrollment-process) - where customer connects Service Provider in Salt Edge Authenticator app; and 
- [Strong Authentication process](#strong-authentication-process) - where customer authorizes any initiated action in Salt Edge Authenticator app (e.g. payment order, add account to TPP app, etc.).

**IMPORTANT: For explanation purposes, in Sequence diagrams are used terms "Identity Service", "Authentication Service" and "Core banking". In your environment there already are these components, which may differ in naming. The "Identity Service Example" covered in current project acts accordingly, in order to provide a general overview of the enrollment and strong authentication flows from the perspective of Service Provider. The Identity Service Example contains the functions that are an add-on to the already existing functions of Identity Service within your environment, that by definition is required to process and store customer identities, roles, credentials, etc.**
___

## Enrollment Process

[![Authenticator_Enrollment_-_Sequence_Diagram](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/images/enrollment-sequence-diagram.svg)](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/images/enrollment-sequence-diagram.svg)

**Click on IMAGE to enlarge the Sequence Diagram.**

*Flow starts with introduction of Strong Customer Authentication by Service Provider. Here, Customer has 2 choices, either to scan QR code using Authenticator app, or to access Deep Link if seeing the SCA instructions directly from a smartphone.*

**QR code scanning flow:**  
- **Customer** accesses web page of Service Provider, assuming web page is located on Authentication Service;
- **Authentication Service** shows QR code and introduces new SCA method on web page;
- In regards to SCA method, on web page (**Authentication Service**) are displayed instructions how to download Authenticator app, how to enroll account in Authenticator app and QR code, which contains link to configuration file (‘configuration_url’);
- **Customer** follows instruction, installs Salt Edge Authenticator app on his smartphone;
- **Customer** opens Salt Edge Authenticator app;
- **Customer** by means of Authenticator app scans provided QR code;
- **Authenticator app** accesses the ‘configuration_url’ to get the configurations;
- **Authentication Service** responds with ‘connect_url’ and configurations.

**Accessing Deep Link flow:**  
- **Customer** accesses web page/mobile app of Service Provider from smartphone, assuming web page is located on Authentication Service;
- **Authentication Service** shows Deep Link button and introduces new SCA method on web page;
- In regards to SCA method, on web page (**Authentication Service**) are displayed instructions how to download Authenticator app, how to enroll account in Authenticator app and use Deep Link, which contains link to configuration file (‘configuration_url’);
- **Customer** follows instruction, installs Salt Edge Authenticator app on his smartphone;
- **Customer** taps on Deep Link, Authenticator app opens and enrollment process starts automatically;
- **Authenticator app** accesses the ‘configuration_url’ to get the configurations;
- **Authentication Service** responds with ‘connect_url’ and configurations.

**After either of the flows is completed, enrollment flow continues as following:**  
- **Authenticator app** creates new ‘connection’ and a pair of RSA keys - ‘private_key’ and ‘public_key’ for the ‘connection’;
- **Authenticator app** accesses ‘connect_url’ to make a request for a new connection on Service Provider's side. The request contains ‘push_token’, ‘public_key’ and ‘return_url’;
- **Authentication Service** sends request to create connection to Identity Service;
- **Identity Service** creates new ‘connection’, stores ‘push_token’, ‘public_key’ and ‘return_url’;
- **Identity Service** returns successful result to Authentication Service.
- **Authentication Service** requires to identify the Customer, and returns to Authenticator app the [Sign in URL (’connect_url’ (2))](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/IDENTITY_SERVICE_API.md#response-parameters-1);
- **Authenticator app** opens Web View;
- **Authenticator app** accesses Sign in URL (’connect_url’ (2));
- **Authentication Service** shows to Customer specific “Sign in” page;
- **Customer** provides his credentials to authenticate;
- **Authentication Service** sends credentials to Identity Service;
- **Identity Service** verifies the credentials, and creates ‘access_token’ for ‘connection’ of the particular user;
- **Identity Service** returns ‘return_url’ and ‘access_token’ to Authentication Service;
- **Authentication Service** via redirect appeals to ‘return_url’ with ‘access_token’;
- **Authenticator app** receives redirect request, closes the WebView and adds ‘access_token’ to ‘connection’;
- **Authenticator app** adds new provider ‘connection’;
- **Authenticator app** adds new provider to the providers list, which is displayed to Customer.

#### Dynamic Connect

Besides the standard enrollment flow, where customer passes authentication in Salt Edge Authenticator's Web View, provider has a possibility to generate the Deep Link (QR code) with additional parameter `connect_query` to identify the customer ([API documentation](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/IDENTITY_SERVICE_API.md#deep-link)). The Dynamic Connect presumes that customer has already passed the authentication process, resulting in a personalized Deep Link (QR code).
 
<details>
  <summary><b>Click here for more information regarding the "Dynamic Connect"</b></summary>

[![Authenticator_Enrollment_-_Sequence_Diagram](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/images/enrollment-sequence-diagram-dynamic-connect.svg)](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/images/enrollment-sequence-diagram-dynamic-connect.svg)

**Click on IMAGE to enlarge the Sequence Diagram.**

*Flow starts with introduction of Strong Customer Authentication by Service Provider. Here, Customer authenticates himself as a first step. Then, Customer has 2 choices, either to scan QR code using Authenticator app, or to access Deep Link if seeing the SCA instructions directly from a smartphone.*

In comparison to the standard Connect flow, the Dynamic Connect flow presumes that Customer is already authenticated. Hence, for Customer are provided personalized QR code and Deep Link, which contain the `connect_query` parameter for `user` identification by Identity Service. For this reason, with "POST /connections" request, is also provided additional authentication parameter and in return Salt Edge Authenticator app receives `access_token` after what QR code is scanned or Deep Link is accessed.

The Dynamic Connect flow for enrollment eases the enrollment procedure, not requesting the Customer to pass the familiar authentication flow inside Salt Edge Authenticator app, in case Customer has already passed authentication flow on side of Web/Mobile app. Salt Edge suggests for the "Authorized QR code/Deep Link" (which contains `connect_query`) to have the expiration time, being refreshed e.g. every 5 minutes.

</details>

___

## Strong Authentication Process

[![Authenticator_Strong_Authentication_-_Sequence_Diagram](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/images/strong-authentication-sequence-diagram.svg)](https://github.com/saltedge/sca-identity-service-example/blob/master/docs/images/strong-authentication-sequence-diagram.svg)

**Click on IMAGE to enlarge the Sequence Diagram.**

*Flow starts with the redirect from Web or Mobile app to the “Sign in” page of the Service Provider.*

- **Customer** is redirected from Web or Mobile app to “Sign in” web page of Service Provider, assuming web page is located on Authentication Service. Customer provides his credentials to authenticate;
- **Authentication Service** sends credentials to Identity Service;
- **Identity Service** verifies the credentials;
- **Identity Service** returns the successful result to Authentication Service.
- **Authentication Service** signs Customer in. As a result, customer has his accounts and transactions available in Web or Mobile app;
- **Customer** by means of Web or Mobile app initiates a payment order, providing information on ‘payee’ details and ‘amount’;
- **Web or Mobile app** sends request to Authentication Service to initiate a payment order, providing ‘payee’ details and ‘amount’;
- **Authentication Service** sends the payment initiation request to Core banking;
- **Core banking** first of all verifies whether an exemption has to be applied. In case SCA and/or Dynamic Linking is required, Core banking generates ‘authorization_code’, based on ‘payee’ details and ‘amount’, and generates user-friendly message with ‘title’ and ‘description’ to display in Authenticator app;
- **Core banking** sends request to Identity Service to start strong customer authentication, provides ‘authorization_code’, ‘title’ and ‘description;
- **Identity Service** creates ‘authorization’ for particular user by ‘user_id’, which contains ‘authorization_code’, ‘title’ and ‘description;
- **Identity Service** finds ‘connection’ related to this particular user;
- **Identity Service** sends request to send notification about pending authorization to Authentication Service, provides ‘authorization_id', 'connection_id' and 'push_token';
- **Authentication Service** sends request to send notification with authorization_id', 'connection_id' at 'push_token' to Push Service;
- **Push Service** sends push notification via FCM/APNS at ‘push_token’,  provides 'authorization_id' & 'connection_id';
- **Authenticator** app shows push notification to the Customer;
- **Customer** clicks on push notification. Authenticator app opens, Customer unlocks app with PIN or biometric input;
- **Authenticator app** starts polling process, to get ‘authorization’ from Authentication Service by ‘authorization_id’. All requests to Authentication Service are signed with connection ‘private_key’;
- **Authentication Service** sends get 'authorization' request  by 'authorization_id' to Identity Service;
- **Identity Service** verifies the signature with connection ‘public_key’. If signature is successfully verified, Identity Service encrypts the ‘authorization’ with connection ‘public_key’;
- **Identity Service** returns encrypted ‘authorization’ to the Authentication Service;
- **Authentication Service** returns encrypted ‘authorization’ to Authenticator app;
- **Authenticator app** decrypts ‘authorization’ with connection ‘private_key’;
- **Authenticator app** displays ‘title’ and ‘description’ to Customer, waiting for the action authorization;
- **Customer** verifies the payment details  from 'title' and ‘description’, which contain info on ‘amount’ and ‘payee’, and authorizes payment by tapping on ‘Allow’;
- **Authenticator app** creates 'confirmation_request'  containing 'authorization_code'  and 'confirm:true' parameter. Authenticator app signs ‘confirmation_request’ with connection 'private_key';
- **Authenticator app** sends the signed ‘confirmation_request’ to confirm 'authorization' to Authentication Service;
- **Authentication Service** sends signed ‘confirmation_request’ to confirm 'authorization' to Identity Service;
- **Identity Service** verifies signature of ‘confirmation_request’ with connection ‘public_key’. If signature is successfully verified, Identity Service compares the received ‘authorization_code’ with the ‘authorization_code’ from ‘authorization’;
- If the received ‘authorization_code’ coincides with the ‘authorization_code’ from ‘authorization’, **Identity Service** returns the successful result to Authentication Service;
- **Authentication Service** returns the successful result to Authenticator app;
- **Authenticator app** closes;
- Simultaneously, **Identity Service** returns the successful result to Core banking;
- **Core banking** executes the payment;
- **Core banking** returns the successful result to Authentication Service;
- **Authentication Service** returns the successful result to Web or Mobile app;
- **Web or Mobile app** displays the successful payment execution result to the Customer.