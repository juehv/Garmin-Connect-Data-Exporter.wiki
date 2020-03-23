### Overview
The DiaConvert plugin consists of two parts: the website and the [Node.js](https://nodejs.org/en/about/) [functions](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions). While the users interact with the [website](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website), which needs to be running on a web server, the [website](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website) triggers different [functions](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions), which then are executed on [AWS Lambda](https://aws.amazon.com/lambda/features/?nc1=h_ls). All of the data is being stored in [DynamoDB](https://aws.amazon.com/dynamodb/?nc1=h_ls) tables connected to the [functions](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions).

Instructions for setup can be found [here](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Setup).

The workflow of the plugin is the following:
***

#### User registration
* a new user enters his information into the [registration website](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#registration)
* the website transmits the received information to the [start_oauth function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#starting-user-registration)
* the functions communicates with Garmin and redirects the user to a verification site
* the user agrees to the connection of his Garmin-Connect account with DiaConvert
* Garmin redirects the user to the API of the [callback function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#finalizing-user-registration)
* the function requests a User Access Token from Garmin and redirects the user to the [oauth-callback site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#oauth-callback)
* the site tells the user to wait a few minutes, until his account is created

***

#### Connecting with Google Fit
* a user clicks the button on the [google connection website](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#google-connection)
* the site redirects him to a Google website
* the user logs in with his Google account and agrees to sharing his data with DiaConvert
* Google redirects the user to the [google callback website](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#google-callback)
* the user chooses, if he wants to link an existing DiaConvert account or create a new one, and enters the needed information
* the website transmits the received information to the [google_registration function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#connecting-with-google)
* the function either checks, if the received password was correct and updates the existing account with the Google token, or creates a new account with the received data and the Google token
* the function sends feedback to the website, which displays the according success- or error- message to the user


***

#### Receiving and storing fitness data
* the Garmin API sends a ping notification to the [ping handler function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#ping-handling)
* the function requests the fitness data from the URL, that was received with the ping, and stores it into the database


***

#### Downloading data
* a user enters his e-mail address and password on the [data-download site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#data-download)
* the site contacts the [data-download function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#preparing-fitness-data-for-download)
* the functions collects the data from the database, converts it into ODV using the [odv-converter](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#converting-fitness-data-to-the-OpenDiabetesVault-format) and sends it back to the [data-download site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#data-download)
* the site hands over the data to the user in form of a .json file

***

#### Synchronizing/Downloading Google data
* a user enters his e-mail address and password on the [google-download site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#google-data-downloadsync) and chooses, if he wants to download or only synchronize his data
* the site contacts the [google-data-synchronization function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#synchronizing-google-data)
* the function contacts Google Fit in order to receive the data, that has not been synchronized yet
* after the function returns, the site contacts the [google-download function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#preparing-google-fitness-data-for-download)
* the functions collects the data from the database, converts it into ODV using the [google-odv-converter](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#converting-google-fitness-data-to-the-opendiabetesvault-format) and sends it back to the [google-download site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#google-data-downloadsync)
* the site hands over the data to the user in form of a .json file

***

#### Resetting a password
* a user enters his e-mail address on the [password-reset request site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#password-reset-request)
* the site contacts the [password reset function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#resetting-user-passwords) transmitting the e-mail address
* the function sends an error message, if the e-mail address is not registered, or creates a request and sends a success message back to the [password-reset request site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#password-reset-request)
* the site sends an e-mail to the user containing a link to the [password reset site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#password-reset)
* if the user clicks on the link and enters his desired password, the site transmits the password’s hash to the [password reset function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#resetting-user-passwords)
* the function stores the new password hash

***

#### Reconnecting an account
* a user enters his e-mail address and password on the [reconnect site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#reconnect-garmin-connect)
* the website transmits the received information to the [start_oauth function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#starting-user-registration)
* the functions checks, if the received password hash is correct, and then communicates with Garmin and redirects the user to a verification site
* the user agrees to the connection of his Garmin-Connect account with DiaConvert
* Garmin redirects the user to the API of the [callback function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#finalizing-user-registration)
* the function requests a User Access Token from Garmin and redirects the user to the [oauth-callback site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#oauth-callback)
* the site tells the user to wait a few minutes, until his account is created

***

#### Deleting an account
* a user enters his e-mail address and password on the [delete-account site](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Website#delete-a-diaconvert-account) and confirms that he wants to delete his account
* the site transmits the received information to the [delete-account function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#deleting-user-account)
* the functions checks, if the received password hash is correct, and then deletes all data associated with the users account from the database