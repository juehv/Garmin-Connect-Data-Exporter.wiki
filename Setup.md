If you want to run DiaConvert yourself, you need to setup both the website and the AWS Lambda functions separately. To be able to run the functions, you need to have an [AWS account](https://aws.amazon.com/?nc1=h_ls). 


### Preparations
The access.json has different values, that need to be filled in:
* key: the consumer-key of your Garmin-Connect application
* secret: the consumer-secret of your Garmin-Connect application
* app_secret: the secret used to verify the website’s calls to the Lambda-APIs, create a random string for that
* encPW: the password used to symmetrically en-/decrypt the user access token secrets, create a random string with 32 characters for that
* dataEncPW: the password used to symmetrically en-/decrypt the fitness data, create a random string with 32 characters for that
* pubKey: the public rsa key used to encrypt the fitness data before sending it to the website, create a rsa key pair, fill in the public key and save the private key for later

Now do the same for the google_access.json. It needs the following values:
* id: the client ID from the Google API Console
* secret: the client secret from the Google API Console
* app_secret: the secret used to verify the website’s calls to the Lambda-APIs, create a random string for that
* encPW: the password used to symmetrically en-/decrypt the refresh tokens, create a random string with 32 characters for that
* dataEncPW: the password used to symmetrically en-/decrypt the fitness data, create a random string with 32 characters for that

After creating these values, create a ZIP file containing only your access.json and a ZIP file containing only your google_access.json.
Then create layers on AWS Lambda (go to AWS Lambda -> Layers), one for each of this two ZIP files and every ZIP file in /BP2019Garmin/lambda layers. While doing this, choose Node.js 10.x as a compatible runtime.

Now you need to go to DynamoDB and create the following tables: 
* FitnessData: partition key = “UserID”, sort key = “SummaryID”
* RequestToken: partition key = “Token” 
* UserAccessTokens: partition key = “UAT”
* UserData: partition key = “Mail”

After that, proceed to setting up the different Lambda functions.

***

### Lambda functions setup

#### start_oauth
Create a function, choose runtime “Node.js 10.x” and add the code from /BP2019Garmin/start_oauth/index.js. Then add an API Gateway and the oauth-, request- and access-layers. Change the timeout setting to 30 seconds and give the function access to the RequestToken, UserAccessTokens and UserData tables.

#### callback
Create a function, choose runtime “Node.js 10.x” and add the code from /BP2019Garmin/callback/index.js. Then add an API Gateway and the oauth-, request-, access- and encryption-layers. Change the timeout setting to 30 seconds and give the function access to the RequestToken, UserAccessTokens and UserData tables.


#### ping
Create a function, choose runtime “Node.js 10.x” and add the code from /BP2019Garmin/ping/index.js. Then add an API Gateway and the oauth-, request-, access- and encryption-layers. Change the timeout setting to 30 seconds and give the function access to the FitnessData, UserAccessTokens and UserData tables.

#### data_download
Create a function, choose runtime “Node.js 10.x” and add the code from /BP2019Garmin/data_download/index.js. Then add an API Gateway and the jszip-, node-rsa-, access-, encryption- and odv_converter-layers. Change the timeout setting to 30 seconds and give the function access to the FitnessData and UserData tables.

#### password_reset
Create a function, choose runtime “Node.js 10.x” and add the code from /BP2019Garmin/password_reset/index.js. Then add an API Gateway and the access-layer. Change the timeout setting to 30 seconds and give the function access to the UserData table.

#### google_registration
Create a function, choose runtime “Node.js 10.x” and add the code from /BP2019Garmin/google_registration/index.js. Then add an API Gateway and the google_access- and googleapis-layers.  Change the timeout setting to 30 seconds and give the function access to the UserData table.

***

### Website setup

In order to be able to host the website, you need to have a server capable of running a webserver. Running the website using composer is the preferred method, as it enables you to update the used packages easily. Apart from that, running it without composer is possible as well.
In case you are going to host the website without using composer, skip steps 4 and 7.

1. Make sure PHP and a webserver are installed on your server.
2. Install the following PHP-extensions: php7.2-zip, php7.2-gd, php7.2-curl, php7.2-zip, php-fpm, php7.2-fpm, php7.2-cli, php7.2-common. According to the PHP-version you are using (“php --version”), 7.2 needs to be replaced with your version.
3. Delete index.html in /var/www/html on your server
4. Install composer following [this](https://getcomposer.org/doc/00-intro.md) instructions.
5. Upload the contents from /BP2019Garmin/website/public to /var/www/html on your server
6. Upload everything else from within /BP2019Garmin/website to /var/www on your server (exclude /BP2019Garmin/website/public in this step)
7. Execute “composer install” in /var/www
8. Restart the webserver

Now you need to change the values in the config.php in /var/www:
* $secret: the app_secret from your access.json
* $start_oauth_link: the link to the API of your start_oauth function
* $password_reset_link: the link to the API of your password_reset function
* $google_link: the link to the API of your google_registration function
* $dd_link: the link to the API of your data_download function
* $dd_rsa_private_key: the rsa private key you created for your access.json
* $SMTPSecure: either “tls” or “ssl”, depends on the mail provider you are using
* $port: port used to send e-mails
* $host: smtp-server of your mail provider (e.g. smtp.gmail.com)
* $username: e-mail address used to send the registration and password reset mails
* $mail_password: password for the e-mail address
* $charSet: charset to be used in the e-mails
* $reg_receiver: e-mail address that should receive the registration mails
* $reg_sender_mail: sender address displayed in the registration mails
* $reg_sender_name: sender name displayed in the registration mails
* $reg_subject: subject for the registration mails
* $pw_sender_mail: sender address displayed in the password reset mails
* $pw_sender_name: sender name displayed in the password reset mails
* $pw_mail_content_link: URL leading to your website

Finally, you need to change the $reg_privacy_path in line 23 in “de.php” and “en.php” (in /var/www). Fill in the paths to the according privacy-protection files.
