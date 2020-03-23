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
* ext-openssl
* setasign/fpdf
* setasign/fpdi-fpdf
* phpseclib/phpseclib

***

#### Registration
First the registration site (index.php) reads the users input and validates its correctness. It checks, if all input forms contain text, if the e-mail address has the correct form, if the password equals the repeated password and if the user agreed to the terms of use. Then the password is hashed using sha3-512.
After that the site fills in the users name and the current date into the template for the terms of use and sends it as a PDF to the e-mail address specified in the config.php.
Then the site makes a post request to the start_oauth function’s API, transmitting its authentication secret, the users e-mail address and the password hash. 
Finally, the user either gets shown an error message, telling him the entered e-mail address is already registered, or he gets redirected to the URL that was received as an answer from the start_oauth function.

***

#### Oauth-Callback
The Oauth-Callback site (callback.php) is only used, when the Garmin website redirects users to it, after they agreed to the connection of their Garmin-Connect account with DiaConvert. This site only displays a short text, telling the user to wait a few minutes until their DiaConvert account has been created. This text can be edited in the config.php.

***

#### Data download
The Data download site (data-download.php) checks if the input forms contain text and if the e-mail address has the correct form, hashes the password using sha3-512 and makes a post request to the data_download function’s API. The request contains the authentication secret, the users e-mail address and the hashed password. Then the website either displays an error message, telling the user the entered password was wrong, or decrypts the received fitness data and sends the required JSON file containing the users fitness data to the users browser.

***

#### Password reset request
The Password reset request site (password-reset.php) first checks, if an e-mail address with the correct form has been entered. After that it makes a post request to the password_reset function’s API, transmitting the e-mail address, a random value for identifying the request later and the authentication secret.  After the API’s answer the site sends an e-mail to the entered e-mail address, if the address is registered at DiaConvert. The e-mail contains a link, including the random value and the address, which can be used to reset the password. 
In all cases the site then displays a message, telling the user that an e-mail has been sent, even if no e-mail has been sent, in case the address was not already registered. This is done to prevent the possibility of requesting password-reset e-mails to find out, which ones are already registered.

***

#### Password reset
The password reset site (password.php) first reads the random value and e-mail address received through the called URL, checking if they contain text. Then it checks, if two passwords were entered and if they are equal. If they are, the password gets hashed using sha3-512 and transmitted to the password_reset function’s API through a post request, alongside with the e-mail address, the random value and the authentication secret. 
After the API’s answer the site either displays a success message, if the new password has been set, or an error message, if the password reset request was invalid. A password reset request can be invalid if it is too old or has already been used. 

***

#### Reconnect Garmin-Connect
The site for reconnecting with Garmin-Connect (reconnect.php) checks, if an e-mail address in the correct form and a password have been entered, hashes the password using sha3-512 and makes a post request to the start_oauth function’s API. The post request transmits the e-mail address, the password hash, the authentication secret and the code-word “reconnect”.
After the API’s answer the website either displays an error message, if the login with the entered e-mail address and password was not successful, or redirects the user to the Garmin website for agreeing to the connection with DiaConvert.

***

#### Connect with Google Fit
The site for starting the connection with Google Fit (google.php) makes a post request to the google_registration function's API, transmitting only the authentication secret. After that the user is redirected to the Google-URL received as the response.
The site for finalizing the connection with Google Fit (google-callback.php) lets the user choose, if he already has a DiaConvert account or if he wants to create a new one. According to that, the site either transmits only authentication secret, e-mail address and password hash to the google_registration function's API for validation, or acts like the index.php site in order to create a new account.

***

#### Google data download/sync
The site for syncing and downloading Google data (google-download.php) lets the user choose, if he only wants to synchronize or also download his data. First the site makes a post request to the google_data_sync function's API transmitting authentication secret, e-mail address and password hash in order to start the synchronization process.
If the user chose to download his data, the site then proceeds to contact the google_download function's API, similar to the way the data-download.php site contacts the data_download function.

***

#### Delete a DiaConvert account
The site for deleting DiaConvert accounts (delete-account.php) reads the e-mail address and password given by the user, hashes the password and contacts the delete_account function's API after a confirmation popup. With the post request, the authentication secret, e-mail address and password hash are transmitted.

***

#### Configuration file
In the configuration file (config.php) you can change:
* the secret used to authenticate the website when communicating with the functions
* the titles and headlines
* the e-mail account used to send e-mails, e.g. for resetting passwords
* the messages and errors displayed to the users
* the links to the function’s APIs
* the private RSA key used to decrypt the received fitness data
