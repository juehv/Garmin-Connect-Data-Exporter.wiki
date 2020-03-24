If you want to run DiaConvert yourself, you need to setup both the website and the AWS Lambda functions separately. To be able to run the functions, you need to have an [AWS account](https://aws.amazon.com/?nc1=h_ls). 

Before setting up website and functions, you need to create an application at the [Garmin Developer Portal](https://developerportal.garmin.com/) and a project at the [Google API Console](https://console.developers.google.com/projectselector2/apis/dashboard).

In order to set up the Garmin application, you need to have a program at the [Garmin Developer Portal](https://developerportal.garmin.com/). Then head to the tab "Apps" and create a new app. Fill in the required information, use a placeholder for the callback URL and confirm. Remember to come back later, as you need to change the callback URL to the API of your [callback lambda function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#finalizing-user-registration).
Go to "API Tools" -> "Endpoint Configuration" and make sure all endpoints are enabled and linked to the API of your [ping lambda function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#ping-handling).

In order to set up the Google project, follow the steps of the paragraph "Setting up OAuth 2.0" on [this page](https://developers.google.com/identity/protocols/oauth2/openid-connect#appsetup). Keep in mind to use a placeholder when setting the redirect URI, come back later and change it to the API of your [google_registration lambda function](https://github.com/jjoonnaasss/BP2019Garmin/wiki/Functions#registrating-google-fit).

Now proceed to the following insctructions.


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


1. After creating these values, create a ZIP file (access.zip) containing only 
your access.json and a ZIP file (google_access.zip) containing only your google_access.json.
2. Open the [AWS management console](console.aws.amazon.com/console); then, under "AWS services", click on Lambda.
Alternatively, click [here](console.aws.amazon.com/lambda).
3. Click on "Layers" in the sidebar on the left.
4. Repeat the following steps for access.zip, google_access.zip and every ZIP file
in the repo's "lambda layers" folder:
* Click on "Create layer".
* As the name, enter the filename of the ZIP file without the .zip suffix
(e.g. for access.zip, enter access)
* Click on "Upload" and select the file.
* Under "Compatible runtimes", select Node.js 10.x.
* Click on "Create".
5. Now, set up the DynamoDB tables.
Click on "Services" in the navbar at the top and select "DynamoDB" or click [here](console.aws.amazon.com/dynamodb).
6. Click on "Create table".
7. Enter "FitnessData" for the table name and "UserID" for the partition key.
8. Check "Add sort key" and enter "SummaryID".
9. Click "Create".
10. Click on "Create table".
11. Enter "RequestToken" for the table name and "Token" for the partition key.
12. Click "Create".
13. Click on "Create table".
14. Enter "UserAccessTokens" for the table name and "UAT" for the partition key.
15. Click "Create".
16. Click on "Create table".
17. Enter "UserData" for the table name and "Mail" for the partition key.
18. Click "Create".
19. Click on "Create table".
20. Enter "GoogleData" for the table name and "Mail" for the partition key.
8. Check "Add sort key" and enter "ExportTime".
21. Click "Create".


After that, proceed to setting up the different Lambda functions.

***

### Lambda functions setup

To get to the AWS Lambda functions overview, open the [Lambda dashboard](console.aws.amazon.com/lambda) and
click on "Functions".

#### Find DynamoDB Table ARNs
1. Under Services, open "DynamoDB".
2. Click on "Tables".
3. For each table, do the following:
* Click on the table's name on the left.
* In the "Overview" tab, find the entry "Amazon Resource Name (ARN)" and note its value (this will be needed later).

#### Create start_oauth
1. In the AWS Lambda functions overview, click on "Create function".
2. Under "Function name", enter "start_oauth".
3. Under "Runtime", select "Node.js 10.x".
4. Click on "Create function".
5. In the code editor under "Function code", copy & paste the contents of "start_oauth/index.js".
(If you don't see an editor, select "Edit code inline" under "Code entry type".)
6. Under "Designer", click on "Add trigger".
7. Select "API Gateway".
8. Under "API", select "Create a new API".
9. Under "Template", select "REST API".
10. Under "Security", select "Open".
11. Click on "Additional settings".
12. Under "API name", enter "lambda-api".
11. Click on the orange "Add" Button.
12. You should now be back to the configuration tab for the "start_oauth" lambda. Under "Designer", click on "Layers".
13. Click on "Add a Layer".
14. Under "Name", select "oauth".
15. Under "Version", select the highest version (there should only be a version 1).
16. Click on "Add".
17. Repeat the last four steps for the layers "request" and "access".
18. Under "Designer", click on "start_oauth".
19. Scroll down to "Basic settings" and click "Edit".
20. Set "Timeout" to 30 seconds.
21. Click on "save".
22. Under "Execution Role", click on "View the role [...] on the IAM console."
23. Click on "Add inline policy".
25. Switch to the "JSON" tab and enter the following
(replace {RequestToken ARN}, {UserAccessTokens ARN} and {UserData ARN} with
the Amazon Resource Names (ARNs) of the RequestToken, UserAccessTokens and UserData tables):

```{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:DescribeReservedCapacityOfferings",
                "dynamodb:ListGlobalTables",
                "dynamodb:ListTables",
                "dynamodb:DescribeReservedCapacity",
                "dynamodb:ListBackups",
                "dynamodb:PurchaseReservedCapacityOfferings",
                "dynamodb:DescribeLimits",
                "dynamodb:ListStreams"
            ],
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "dynamodb:*",
            "Resource": [
                "{RequestToken ARN}",
                "{UserAccessTokens ARN}",
                "{UserData ARN}",
                "arn:aws:dynamodb:*:*:table/*/index/*",
                "arn:aws:dynamodb:*:*:table/*/stream/*",
                "arn:aws:dynamodb:*:*:table/*/backup/*",
                "arn:aws:dynamodb::*:global-table/*"
            ]
        }
    ]
}
```

26. Click on "Review Policy".
27. Under "Name", enter "Access"
28. Click on "Create Policy".

#### Create callback
1. In the AWS Lambda functions overview, click on "Create function".
2. Under "Function name", enter "callback".
3. Under "Runtime", select "Node.js 10.x".
4. Click on "Create function".
5. In the code editor under "Function code", copy & paste the contents of "callback/index.js". Then replace the IP (192.168.178.5) in line 66 with the URL of your webserver.
(If you don't see an editor, select "Edit code inline" under "Code entry type".)
6. Under "Designer", click on "Add trigger".
7. Select "API Gateway".
8. Under "API", select "lambda-api".
9. Under "Security", select "Open".
10. Click on "Add".
11. You should now be back to the configuration tab for the "callback" lambda. Under "Designer", click on "Layers".
12. Click on "Add a Layer".
13. Under "Name", select "oauth".
14. Under "Version", select the highest version (there should only be a version 1).
15. Click on "Add".
16. Repeat the last four steps for the layers "request", "access" and "encryption".
17. Under "Designer", click on "callback".
18. Scroll down to "Basic settings" and click "Edit".
19. Set "Timeout" to 30 seconds.
20. Click on "save".
21. Under "Execution Role", click on "View the role [...] on the IAM console."
22. Click on "Add inline policy".
23. Switch to the "JSON" tab and enter the following
(replace {RequestToken ARN}, {UserAccessTokens ARN} and {UserData ARN} with
the Amazon Resource Names (ARNs) of the RequestToken, UserAccessTokens and UserData tables):

```{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:DescribeReservedCapacityOfferings",
                "dynamodb:ListGlobalTables",
                "dynamodb:ListTables",
                "dynamodb:DescribeReservedCapacity",
                "dynamodb:ListBackups",
                "dynamodb:PurchaseReservedCapacityOfferings",
                "dynamodb:DescribeLimits",
                "dynamodb:ListStreams"
            ],
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "dynamodb:*",
            "Resource": [
                "{RequestToken ARN}",
                "{UserAccessTokens ARN}",
                "{UserData ARN}",
                "arn:aws:dynamodb:*:*:table/*/index/*",
                "arn:aws:dynamodb:*:*:table/*/stream/*",
                "arn:aws:dynamodb:*:*:table/*/backup/*",
                "arn:aws:dynamodb::*:global-table/*"
            ]
        }
    ]
}
```

24. Click on "Review Policy".
25. Under "Name", enter "Access"
26. Click on "Create Policy".

#### Create ping
1. In the AWS Lambda functions overview, click on "Create function".
2. Under "Function name", enter "ping".
3. Under "Runtime", select "Node.js 10.x".
4. Click on "Create function".
5. In the code editor under "Function code", copy & paste the contents of "ping/index.js".
(If you don't see an editor, select "Edit code inline" under "Code entry type".)
6. Under "Designer", click on "Add trigger".
7. Select "API Gateway".
8. Under "API", select "lambda-api".
9. Under "Security", select "Open".
10. Click on "Add".
11. You should now be back to the configuration tab for the "ping" lambda. Under "Designer", click on "Layers".
12. Click on "Add a Layer".
13. Under "Name", select "oauth".
14. Under "Version", select the highest version (there should only be a version 1).
15. Click on "Add".
16. Repeat the last four steps for the layers "request", "access" and "encryption".
17. Under "Designer", click on "ping".
18. Scroll down to "Basic settings" and click "Edit".
19. Set "Timeout" to 30 seconds.
20. Click on "save".
21. Under "Execution Role", click on "View the role [...] on the IAM console."
22. Click on "Add inline policy".
23. Switch to the "JSON" tab and enter the following
(replace {FitnessData ARN}, {UserAccessTokens ARN} and {UserData ARN} with
the Amazon Resource Names (ARNs) of the FitnessData, UserAccessTokens and UserData tables):

```{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:DescribeReservedCapacityOfferings",
                "dynamodb:ListGlobalTables",
                "dynamodb:ListTables",
                "dynamodb:DescribeReservedCapacity",
                "dynamodb:ListBackups",
                "dynamodb:PurchaseReservedCapacityOfferings",
                "dynamodb:DescribeLimits",
                "dynamodb:ListStreams"
            ],
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "dynamodb:*",
            "Resource": [
                "{FitnessData ARN}",
                "{UserAccessTokens ARN}",
                "{UserData ARN}",
                "arn:aws:dynamodb:*:*:table/*/index/*",
                "arn:aws:dynamodb:*:*:table/*/stream/*",
                "arn:aws:dynamodb:*:*:table/*/backup/*",
                "arn:aws:dynamodb::*:global-table/*"
            ]
        }
    ]
}
```

24. Click on "Review Policy".
25. Under "Name", enter "Access"
26. Click on "Create Policy".

#### Create data_download
1. In the AWS Lambda functions overview, click on "Create function".
2. Under "Function name", enter "data_download".
3. Under "Runtime", select "Node.js 10.x".
4. Click on "Create function".
5. In the code editor under "Function code", copy & paste the contents of "data_download/index.js".
(If you don't see an editor, select "Edit code inline" under "Code entry type".)
6. Under "Designer", click on "Add trigger".
7. Select "API Gateway".
8. Under "API", select "lambda-api".
9. Under "Security", select "Open".
10. Click on "Add".
11. You should now be back to the configuration tab for the "data_download" lambda. Under "Designer", click on "Layers".
12. Click on "Add a Layer".
13. Under "Name", select "jszip".
14. Under "Version", select the highest version (there should only be a version 1).
15. Click on "Add".
16. Repeat the last four steps for the layers "node-rsa", "access", "encryption" and "odv_converter".
17. Under "Designer", click on "data_download".
18. Scroll down to "Basic settings" and click "Edit".
19. Set "Timeout" to 30 seconds.
20. Click on "save".
21. Under "Execution Role", click on "View the role [...] on the IAM console."
22. Click on "Add inline policy".
23. Switch to the "JSON" tab and enter the following
(replace {FitnessData ARN} and {UserData ARN} with
the Amazon Resource Names (ARNs) of the FitnessData and UserData tables):

```{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:DescribeReservedCapacityOfferings",
                "dynamodb:ListGlobalTables",
                "dynamodb:ListTables",
                "dynamodb:DescribeReservedCapacity",
                "dynamodb:ListBackups",
                "dynamodb:PurchaseReservedCapacityOfferings",
                "dynamodb:DescribeLimits",
                "dynamodb:ListStreams"
            ],
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "dynamodb:*",
            "Resource": [
                "{FitnessData ARN}",
                "{UserData ARN}",
                "arn:aws:dynamodb:*:*:table/*/index/*",
                "arn:aws:dynamodb:*:*:table/*/stream/*",
                "arn:aws:dynamodb:*:*:table/*/backup/*",
                "arn:aws:dynamodb::*:global-table/*"
            ]
        }
    ]
}
```

24. Click on "Review Policy".
25. Under "Name", enter "Access"
26. Click on "Create Policy".

#### Create password_reset
1. In the AWS Lambda functions overview, click on "Create function".
2. Under "Function name", enter "password_reset".
3. Under "Runtime", select "Node.js 10.x".
4. Click on "Create function".
5. In the code editor under "Function code", copy & paste the contents of "password_reset/index.js".
(If you don't see an editor, select "Edit code inline" under "Code entry type".)
6. Under "Designer", click on "Add trigger".
7. Select "API Gateway".
8. Under "API", select "lambda-api".
9. Under "Security", select "Open".
10. Click on "Add".
11. You should now be back to the configuration tab for the "password_reset" lambda. Under "Designer", click on "Layers".
12. Click on "Add a Layer".
13. Under "Name", select "access".
14. Under "Version", select the highest version (there should only be a version 1).
15. Click on "Add".
16. Under "Designer", click on "password_reset".
17. Scroll down to "Basic settings" and click "Edit".
18. Set "Timeout" to 30 seconds.
19. Click on "save".
20. Under "Execution Role", click on "View the role [...] on the IAM console."
21. Click on "Add inline policy".
22. Switch to the "JSON" tab and enter the following
(replace {UserData ARN} with
the Amazon Resource Names (ARNs) of the UserData table):

```{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:DescribeReservedCapacityOfferings",
                "dynamodb:ListGlobalTables",
                "dynamodb:ListTables",
                "dynamodb:DescribeReservedCapacity",
                "dynamodb:ListBackups",
                "dynamodb:PurchaseReservedCapacityOfferings",
                "dynamodb:DescribeLimits",
                "dynamodb:ListStreams"
            ],
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "dynamodb:*",
            "Resource": [
                "{UserData ARN}",
                "arn:aws:dynamodb:*:*:table/*/index/*",
                "arn:aws:dynamodb:*:*:table/*/stream/*",
                "arn:aws:dynamodb:*:*:table/*/backup/*",
                "arn:aws:dynamodb::*:global-table/*"
            ]
        }
    ]
}
```

23. Click on "Review Policy".
24. Under "Name", enter "Access"
25. Click on "Create Policy".

#### Create google_registration
1. In the AWS Lambda functions overview, click on "Create function".
2. Under "Function name", enter "google_registration".
3. Under "Runtime", select "Node.js 10.x".
4. Click on "Create function".
5. In the code editor under "Function code", copy & paste the contents of "google_registration/index.js". Then replace the IP (192.168.178.5) in line 352 with the URL of your webserver.
(If you don't see an editor, select "Edit code inline" under "Code entry type".)
6. Under "Designer", click on "Add trigger".
7. Select "API Gateway".
8. Under "API", select "lambda-api".
9. Under "Security", select "Open".
10. Click on "Add".
11. You should now be back to the configuration tab for the "google_registration" lambda. Under "Designer", click on "Layers".
12. Click on "Add a Layer".
13. Under "Name", select "google_access".
14. Under "Version", select the highest version (there should only be a version 1).
15. Click on "Add".
16. Repeat the last four steps for the layer "googleapis".
17. Under "Designer", click on "google_registration".
18. Scroll down to "Basic settings" and click "Edit".
19. Set "Timeout" to 30 seconds.
20. Click on "save".
21. Under "Execution Role", click on "View the role [...] on the IAM console."
22. Click on "Add inline policy".
23. Switch to the "JSON" tab and enter the following
(replace {UserData ARN} with
the Amazon Resource Names (ARNs) of the UserData table):

```{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:DescribeReservedCapacityOfferings",
                "dynamodb:ListGlobalTables",
                "dynamodb:ListTables",
                "dynamodb:DescribeReservedCapacity",
                "dynamodb:ListBackups",
                "dynamodb:PurchaseReservedCapacityOfferings",
                "dynamodb:DescribeLimits",
                "dynamodb:ListStreams"
            ],
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "dynamodb:*",
            "Resource": [
                "{UserData ARN}",
                "arn:aws:dynamodb:*:*:table/*/index/*",
                "arn:aws:dynamodb:*:*:table/*/stream/*",
                "arn:aws:dynamodb:*:*:table/*/backup/*",
                "arn:aws:dynamodb::*:global-table/*"
            ]
        }
    ]
}
```

24. Click on "Review Policy".
25. Under "Name", enter "Access"
26. Click on "Create Policy".

#### Create google_data_sync
1. In the AWS Lambda functions overview, click on "Create function".
2. Under "Function name", enter "google_data_sync".
3. Under "Runtime", select "Node.js 10.x".
4. Click on "Create function".
5. In the code editor under "Function code", copy & paste the contents of "google_data_sync/index.js".
(If you don't see an editor, select "Edit code inline" under "Code entry type".)
6. Under "Designer", click on "Add trigger".
7. Select "API Gateway".
8. Under "API", select "lambda-api".
9. Under "Security", select "Open".
10. Click on "Add".
11. You should now be back to the configuration tab for the "google_data_sync" lambda. Under "Designer", click on "Layers".
12. Click on "Add a Layer".
13. Under "Name", select "google_access".
14. Under "Version", select the highest version (there should only be a version 1).
15. Click on "Add".
16. Repeat the last four steps for the layers "request", "googleapis" and "encryption".
17. Under "Designer", click on "data_download_sync".
18. Scroll down to "Basic settings" and click "Edit".
19. Set "Timeout" to 30 seconds.
10. Click on "save".
21. Under "Execution Role", click on "View the role [...] on the IAM console."
22. Click on "Add inline policy".
23. Switch to the "JSON" tab and enter the following
(replace {GoogleData ARN} with
the Amazon Resource Names (ARNs) of the GoogleData table):

```{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:DescribeReservedCapacityOfferings",
                "dynamodb:ListGlobalTables",
                "dynamodb:ListTables",
                "dynamodb:DescribeReservedCapacity",
                "dynamodb:ListBackups",
                "dynamodb:PurchaseReservedCapacityOfferings",
                "dynamodb:DescribeLimits",
                "dynamodb:ListStreams"
            ],
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "dynamodb:*",
            "Resource": [
                "{GoogleData ARN}",
                "dynamodb:ListContributorInsights",
                "arn:aws:dynamodb:*:*:table/*/index/*",
                "arn:aws:dynamodb:*:*:table/*/stream/*",
                "arn:aws:dynamodb:*:*:table/*/backup/*",
                "arn:aws:dynamodb::*:global-table/*"
            ]
        }
    ]
}
```

24. Click on "Review Policy".
25. Under "Name", enter "Access"
26. Click on "Create Policy".

#### Create google_download
1. In the AWS Lambda functions overview, click on "Create function".
2. Under "Function name", enter "google_download".
3. Under "Runtime", select "Node.js 10.x".
4. Click on "Create function".
5. In the code editor under "Function code", copy & paste the contents of "google_download/index.js".
(If you don't see an editor, select "Edit code inline" under "Code entry type".)
6. Under "Designer", click on "Add trigger".
7. Select "API Gateway".
8. Under "API", select "lambda-api".
9. Under "Security", select "Open".
10. Click on "Add".
11. You should now be back to the configuration tab for the "google_download" lambda. Under "Designer", click on "Layers".
12. Click on "Add a Layer".
13. Under "Name", select "google_access".
14. Under "Version", select the highest version (there should only be a version 1).
15. Click on "Add".
16. Repeat the last four steps for the layers "node-rsa", "google_odv_converter" and "encryption".
17. Under "Designer", click on "google_download".
18. Scroll down to "Basic settings" and click "Edit".
19. Set "Timeout" to 30 seconds.
20. Click on "save".
21. Under "Execution Role", click on "View the role [...] on the IAM console."
22. Click on "Add inline policy".
23. Switch to the "JSON" tab and enter the following
(replace {GoogleData ARN} with
the Amazon Resource Names (ARNs) of the GoogleData table):

```{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:ListContributorInsights",
                "dynamodb:DescribeReservedCapacityOfferings",
                "dynamodb:ListGlobalTables",
                "dynamodb:ListTables",
                "dynamodb:DescribeReservedCapacity",
                "dynamodb:ListBackups",
                "dynamodb:PurchaseReservedCapacityOfferings",
                "dynamodb:DescribeLimits",
                "dynamodb:ListStreams"
            ],
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "dynamodb:*",
            "Resource": [
                "{GoogleData ARN}",
                "arn:aws:dynamodb:*:*:table/*/index/*",
                "arn:aws:dynamodb:*:*:table/*/stream/*",
                "arn:aws:dynamodb:*:*:table/*/backup/*",
                "arn:aws:dynamodb::*:global-table/*"
            ]
        }
    ]
}
```

24. Click on "Review Policy".
25. Under "Name", enter "Access"
26. Click on "Create Policy".

#### Create delete_account
1. In the AWS Lambda functions overview, click on "Create function".
2. Under "Function name", enter "delete_account".
3. Under "Runtime", select "Node.js 10.x".
4. Click on "Create function".
5. In the code editor under "Function code", copy & paste the contents of "delete_account/index.js".
(If you don't see an editor, select "Edit code inline" under "Code entry type".)
6. Under "Designer", click on "Add trigger".
7. Select "API Gateway".
8. Under "API", select "lambda-api".
9. Under "Security", select "Open".
10. Click on "Add".
11. You should now be back to the configuration tab for the "delete_account" lambda. Under "Designer", click on "Layers".
12. Click on "Add a Layer".
13. Under "Name", select "access".
14. Under "Version", select the highest version (there should only be a version 1).
15. Click on "Add".
16. Under "Designer", click on "delete_account".
17. Scroll down to "Basic settings" and click "Edit".
18. Set "Timeout" to 30 seconds.
19. Click on "save".
20. Under "Execution Role", click on "View the role [...] on the IAM console."
21. Click on "Add inline policy".
22. Switch to the "JSON" tab and enter the following:

```{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "dynamodb:*",
            "Resource": "*"
        }
    ]
}
```

23. Click on "Review Policy".
24. Under "Name", enter "Access"
25. Click on "Create Policy".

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
* $google_secret: the app_secret from your google_access.json
* $start_oauth_link: the link to the API of your start_oauth function
* $password_reset_link: the link to the API of your password_reset function
* $delete_account_link: the link to the API of your delete_account function
* $google_link: the link to the API of your google_registration function
* $google_d_link: the link to the API of your google_download function
* $google_data_sync_link: the link to the API of your google_data function
* $google_rsa_private_key: the rsa private key you created for your google_access.json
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
