The Node.js functions running on AWS Lambda divide the functionality of the plugin in the following segments:
* [Starting user registration (start_oauth/index.js)](#starting-user-registration)
* [Finalizing user registration (callback/index.js)](#finalizing-user-registration)
* [Encrypting user access token secrets (encryption.js)](#encrypting-user-access-token-secrets)
* [Ping handling (ping/index.js)](#ping-handling)
* [Preparing fitness data for download (data_download/index.js)](#preparing-fitness-data-for-download)
* [Converting fitness data to the OpenDiabetesVault format (odv_converter.js)](#converting-fitness-data-to-the-OpenDiabetesVault-format)
* [Resetting user passwords (password_reset/index.js)](#resetting-user-passwords)

The access.json file is used to store the consumer-key, consumer-secret, the website’s authorization secret, the password used for encrypting and decrypting the user access token’s secrets, the password used for encrypting and decrypting the fitness data stored in the database and the public RSA key used for encrypting the fitness data before sending it to the website. It is used in order for the Node.js functions to be able to access these values without the need of directly writing them in the functions.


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

####  Encrypting user access token secrets and fitness data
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

After that, the function creates an OAuth signature and uses the URL received in the beginning to make a get request. The answer to that request contains the fitness data we want to store, so the function checks, if the received entry is already present in the database. If not, the actual fitness data is symmetrically encrypted and the new entry is written into the database.
***

####  Preparing fitness data for download
The data_download function uses the following libraries:
* [fs](https://nodejs.org/api/fs.html)
* [aws-sdk](https://aws.amazon.com/sdk-for-node-js/?nc1=h_ls)
* [node-rsa](https://www.npmjs.com/package/node-rsa)

The function starts with reading in the e-mail address and password hash received from the website and the access.json. After validating the authorization secret, the User Access Token and userId belonging to the e-mail address are read from the database. Using the userId, the database is scanned for all relevant fitness data entries. In case no userId was found, the User Access Token is used instead.

After decrypting the fitness data, calling the odv_converter with the decrypted data and type the found entries are converted to ODV and then all appended to a string. In the end the string gets encrypted asymmetrically using the [node-rsa](https://www.npmjs.com/package/node-rsa) library and returned to the website, which decrypts it, filters redundant data by calling the "duplicateFilter"-function, builds the filtered data into a .json file and hands it to the user as a download.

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

***

#### Registrating Google Fit
The google_registration function uses the following libraries:
* [googleapis](https://github.com/googleapis/google-api-nodejs-client)
* [fs](https://nodejs.org/api/fs.html)
* [aws-sdk](https://aws.amazon.com/sdk-for-node-js/?nc1=h_ls)

The function starts with reading the access.json. We use the id and secret to initiate the oauth process. This will provide an object with the access token and  refresh token, which we will store in a database. To assure the safetly of the data we will store the data under a random value. 

Then it checks, how many attributes were received from the website, in order to distinguish a new user registration from an existing user reconnecting his account. In case the user wants to create a new account, the function checks, if the given e-mail address is already registered in the database or not. If not, it creates a new entry in our database by using the google token, which we saved in our database in the previous step.

In case the user wants to reconnect his existing account, the function validates the given password hash for the given e-mail address using the database. If the password hash is correct it creates Google_token and GoogleTimestamp as additional values for the already existing user account in our database by using the google token, which we saved in our database in one of our previous steps.

***

#### Synchronizing Google data
The google_data_sync function uses the following libraries:
* [googleapis](https://github.com/googleapis/google-api-nodejs-client)
* [fs](https://nodejs.org/api/fs.html)
* [aws-sdk](https://aws.amazon.com/sdk-for-node-js/?nc1=h_ls)

The function starts with reading in the e-mail address and password hash received from the website and the access.json. We check if the email is already registered and also if it is connected to Google. After authorizing the user we can ask for the fitness data of the specified user and sychronize it by encryting it and saving the data in our database for further use.

***

#### Preparing Google fitness data for download
The google_download function uses the following libraries:
* [fs](https://nodejs.org/api/fs.html)
* [node-rsa](https://www.npmjs.com/package/node-rsa)
* [buffer](https://nodejs.org/api/buffer.html)
* [crypto](https://nodejs.org/api/crypto.html)
* [aws-sdk](https://aws.amazon.com/sdk-for-node-js/?nc1=h_ls)

The function starts with reading in the e-mail address and password hash received from the website and the access.json. After validating the authorization secret, the email is used to scan the database for all relevant fitness data entries. 

After decrypting the fitness data, calling the google_odv_converter with the decrypted data and type the found entries are converted to ODV and then all appended to a string. In the end the string gets encrypted asymmetrically using the node-rsa library and returned to the website, which decrypts it and builds the filtered data into a .json file and hands it to the user as a download.

***

#### Converting Google fitness data to the OpenDiabetesVault format
The google_odv_converter.js function receives fitness data as a JSON object. Depending on the type, different values are read from the JSON object, which are used to create one or more vault entries. Afterwards every redundant data is filtered and we use the left data to create a JSON object, which will be turned into a string and returned. 

***

#### Deleting user account
The delete_account function uses the following libraries:
* [fs](https://nodejs.org/api/fs.html)
* [aws-sdk](https://aws.amazon.com/sdk-for-node-js/?nc1=h_ls)

The function starts with reading in the e-mail address and password hash received from the website and the access.json. 
To delete every data of a specific user we need to check every dynamoDB table for those specific user datas. Since the request token are immediately deleted after requesting for a UAT, we can ignore the "RequestToken"-table. 

To delete a tables content we need the Primary partition key and possibly also the Primary sort key of every table. The Primary partions keys for the tables "FitnessData" and "UserAccessTokens" are saved in the table "UserData", which we can access using the e-mail, which we saved in a parameter in the previous step. The Primary partions key for the table "GoogleData" is also the e-mail address of the specified user.

Since the tables "FitnessData" and "GoogleData" contain multiple datas of the user, we use the functions "onQueryFitness" and "onQueryGoogle" to iterate through the tables and deleting every existing data of the user.