The DiaData plugin consists of two parts: the website and the [Node.js](https://nodejs.org/en/about/) functions. While the users interact with the website, which needs to be running on a web server, the website triggers different functions, which then are executed on [AWS Lambda](https://aws.amazon.com/lambda/features/?nc1=h_ls). All of the data is being stored in [DynamoDB](https://aws.amazon.com/dynamodb/?nc1=h_ls) tables connected to the functions.

### Website
The website is divided in the following tabs:

* [Registration (index.php)](#registration)
* [OAuth-Callback (callback.php)](#oauth-callback)
* [Data download (data-download.php)](#data-download)
* [Password reset request (password-reset.php)](#password-reset-request)
* [Password reset (password.php)](#password-reset)
* [Reconnect Garmin-Connect (reconnect.php)](#reconnect-garmin-connect)


Additionally, there is a [configuration file (config.php)](#configuration-file).
All website tabs share the same navbar, which enables users to quickly navigate between them.

***

#### Dependencies
In order for the website to be run, you need a web server, capable of running PHP (e.g. [Apache2](https://httpd.apache.org/)), with [Composer](https://getcomposer.org/). To make sure, that the website is running without problems,  PHP should be installed with the following modules:

* php-common
* php-fpm
* php7.2-cli
* php7.2-common
* php7.2-curl
* php7.2-fpm
* php7.2-gd
* php7.2-intl
* php7.2-json
* php7.2-mbstring
* php7.2-opcache
* php7.2-readline
* php7.2-xml
* php7.2-xsl
* php7.2-zip

For [Composer](https://getcomposer.org/), the following modules should be installed:
* phpmailer/phpmailer
* ext-curl
* ext-gd
* setasign/fpdf
* setasign/fpdi-fpdf

***

#### Registration
First the registration site (index.php) reads the users input and validates its correctness. It checks, if all input forms contain text, if the e-mail address has the correct form, if the password equals the repeated password and if the user agreed to the terms of use. Then the password is hashed using sha3-512.
After that the site fills in the users name and the current date into the template for the terms of use and sends it as a PDF to the e-mail address specified in the config.php.
Then the site makes a post request to the start_oauth function’s API, transmitting its authentication secret, the users e-mail address and the password hash. 
Finally, the user either gets shown an error message, telling him the entered e-mail address is already registered, or he gets redirected to the URL that was received as an answer from the start_oauth function.

***

#### Oauth-Callback
The Oauth-Callback site (callback.php) is only used, when the Garmin website redirects users to it, after they agreed to the connection of their Garmin-Connect account with DiaData. This site only displays a short text, telling the user to wait a few minutes until their DiaData account has been created. This text can be edited in the config.php.

***

#### Data download
The Data download site (data-download.php) checks if the input forms contain text and if the e-mail address has the correct form, hashes the password using sha3-512 and makes a post request to the data_download function’s API. The request contains the authentication secret, the users e-mail address and the hashed password. Then the website either displays an error message, telling the user the entered password was wrong, or sends the required JSON file containing the users data to the users browser.

***

#### Password reset request
The Password reset request site (password-reset.php) first checks, if an e-mail address with the correct form has been entered. After that it makes a post request to the password_reset function’s API, transmitting the e-mail address, a random value for identifying the request later and the authentication secret.  After the API’s answer the site sends an e-mail to the entered e-mail address, if the address is registered at DiaData. The e-mail contains a link, including the random value and the address, which can be used to reset the password. 
In all cases the site then displays a message, telling the user that an e-mail has been sent, even if no e-mail has been sent, in case the address was not already registered. This is done to prevent the possibility of requesting password-reset e-mails to find out, which ones are already registered.

***

#### Password reset
The password reset site (password.php) first reads the random value and e-mail address received through the called URL, checking if they contain text. Then it checks, if two passwords were entered and if they are equal. If they are, the password gets hashed using sha3-512 and transmitted to the password_reset function’s API through a post request, alongside with the e-mail address, the random value and the authentication secret. 
After the API’s answer the site either displays a success message, if the new password has been set, or an error message, if the password reset request was invalid. A password reset request can be invalid if it is too old or has already been used. 

***

#### Reconnect Garmin-Connect
The site for reconnecting with Garmin-Connect (reconnect.php) checks, if an e-mail address in the correct form and a password have been entered, hashes the password using sha3-512 and makes a post request to the start_oauth function’s API. The post request transmits the e-mail address, the password hash, the authentication secret and the code-word “reconnect”.
After the API’s answer the website either displays an error message, if the login with the entered e-mail address and password was not successful, or redirects the user to the Garmin website for agreeing to the connection with DiaData.

***

#### Configuration file
In the configuration file (config.php) you can change:
* the secret used to authenticate the website when communicating with the functions
* the titles and headlines
* the e-mail account used to send e-mails, e.g. for resetting passwords
* the messages and errors displayed to the users
* the links to the function’s APIs


***
***

### Functions

The Node.js functions running on AWS Lambda divide the functionality of the plugin in the following segments:
* [Starting user registration (start_oauth/index.js)](#starting-user-registration)
* [Finalizing user registration (callback/index.js)](#finalizing-user-registration)
* [Encrypting user access token secrets (encryption.js)](#encrypting-user-access-token-secrets)
* [Ping handling (ping/index.js)](#ping-handling)
* [Preparing fitness data for download (data_download/index.js)](#preparing-fitness-data-for-download)
* [Converting fitness data to the OpenDiabetesVault format (odv_converter.js)](#converting-fitness-data-to-the-OpenDiabetesVault-format)
* [Resetting user passwords (password_reset/index.js)](#resetting-user-passwords)

The access.json file is used to store the consumer-key, consumer-secret, the website’s authorization secret and the password used for encrypting and decrypting the user access token’s secrets. It is used in order for the Node.js functions to be able to access these values without the need of directly writing them in the functions.


***

####  Starting user registration
The start_oauth function uses the following libraries:
* [request](https://github.com/request/request)
* [oauth-1.0a](https://github.com/ddo/oauth-1.0a)
* [crypto](https://nodejs.org/api/crypto.html)
* [querystring](https://nodejs.org/api/querystring.html)
* [fs](https://nodejs.org/api/fs.html)
* [aws-sdk](https://aws.amazon.com/sdk-for-node-js/?nc1=h_ls)

The function starts with reading in the access.json. Then it checks, how many attributes were received from the website, in order to distinguish a new user registration from an existing user reconnecting his account.
In case the user wants to create a new account, the function checks, if the given e-mail address is already registered in the database or not. If not, it jumps to the contact_garmin method to start communication with Garmin.

In case the user wants to reconnect his existing account, the function validates the given password hash for the given e-mail address using the database. If the password hash is correct it jumps to the contact_garmin method to start communication with Garmin.

The contact_garmin function validates the received authorization secret using the data from the access.json. Then it uses the OAuth library to contact the Garmin API, which sends a request token with a secret as an answer. Finally it stores the request token in the database and redirects the user to an URL, which is put together using the request token. At the URL the user is asked to confirm the connection of his Garmin-Connect Account with DiaData. 


***

####  Finalizing user registration
The callback function uses the following libraries:
* [request](https://github.com/request/request)
* [oauth-1.0a](https://github.com/ddo/oauth-1.0a)
* [crypto](https://nodejs.org/api/crypto.html)
* [fs](https://nodejs.org/api/fs.html)
* [aws-sdk](https://aws.amazon.com/sdk-for-node-js/?nc1=h_ls)

The function starts with reading the request token and the verifier from the Garmin API’s request and the data from the access.json. Then it redirects the user to a website telling him to wait a few minutes, until his registration is complete.

After that the function reads the request token’s secret from the database, creates an OAuth signature, uses the signature to make a post request to the Garmin API and deletes the request token from the database, as it is not needed anymore.
Finally, the User Access Token received as an answer to the post request is stored in the database twice. Once together with its secret, and once it is added to the entry containing the users e-mail address and password hash.

***

####  Encrypting user access token secrets
The encryption.js function uses the following functions:
* [crypto](https://nodejs.org/api/crypto.html)
* [buffer](https://nodejs.org/api/buffer.html)

It either encrypts or decrypts the given text with a given password. The boolean decryptBool specifies which functionality you want (true for decryption). The encryption uses utf8 input, hex output and a randomly generated initialization vector.

***

####  Ping handling
The ping function uses the following libraries:
* [request](https://github.com/request/request)
* [oauth-1.0a](https://github.com/ddo/oauth-1.0a)
* [crypto](https://nodejs.org/api/crypto.html)
* [fs](https://nodejs.org/api/fs.html)
* [aws-sdk](https://aws.amazon.com/sdk-for-node-js/?nc1=h_ls)

The function starts with reading in the access.json and parsing the JSON data received from the ping call. It sends statuscode 200 back to the Garmin API and updates the database entry containing e-mail address, password hash and User Access Token in order to add the received userId to the user.

After that, the function creates an OAuth signature and uses the URL received in the beginning to make a get request. The answer to that request contains the fitness data we want to store, so the function checks, if the received entry is already present in the database. If not, the new entry is written into the database.
***

####  Preparing fitness data for download
The data_download function uses the following libraries:
* [fs](https://nodejs.org/api/fs.html)
* [aws-sdk](https://aws.amazon.com/sdk-for-node-js/?nc1=h_ls)

The function starts with reading in and the e-mail address and password hash received from the website and the access.json. After validating the authorization secret, the User Access Token and userId belonging to the e-mail address are read from the database. Using the userId, the database is scanned for all relevant fitness data entries. In case no userId was found, the User Access Token is used instead. Calling the odv_converter with data and type the found entries are converted to ODV and then all appended to a string. In the end the string gets returned to the website, which builds it into a .json file and hands it to the user as a download.

***

#### Converting fitness data to the OpenDiabetesVault format
The odv_converter.js function receives fitness data as a JSON object and the type of the fitness data as a string. Depending on the type, different values are read from the JSON object, which are used to create one or more vault entries. Finally the array containing the vault entries is returned, possibly empty, if the type was not recognized.


***

####  Resetting user passwords
The password_reset function uses the following libraries:
* [fs](https://nodejs.org/api/fs.html)
* [aws-sdk](https://aws.amazon.com/sdk-for-node-js/?nc1=h_ls)

The function starts with reading in the access.json. Depending on the amount of parameters received from the website, the function needs to create a new password reset request or actually change a password.

In case a request should be created, the authorization secret is validated, the parameters from the website are read in and the user’s database entry belonging to the received e-mail address is updated, adding the current timestamp and the received random value. Depending on the success of the update, “error” or “success” is sent back to the website.

In case a password should be changed, the authorization secret is validated, the parameters from the website are read in and the needed timestamp and random value are read from the database. If the timestamp is too old, an error message is sent to the website. If not, the new password hash, which was received from the website, is used to overwrite the old password hash stored in the database.