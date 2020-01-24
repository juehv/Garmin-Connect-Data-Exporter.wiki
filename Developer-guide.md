The DiaData plugin consists of two parts: the website and the [Node.js](https://nodejs.org/en/about/) functions. While the users interact with the website, which needs to be running on a web server, the website triggers different functions, which then are executed on [AWS Lambda](https://aws.amazon.com/lambda/features/?nc1=h_ls). All of the data is being stored in [DynamoDB](https://aws.amazon.com/dynamodb/?nc1=h_ls) tables connected to the functions.

### Website
The website is divided in the following tabs:

* [Registration (index.php)](#registration-(index.php))
* [OAuth-Callback (callback.php)](#oauth-callback-(callback.php))
* [Data download (data-download.php)](#data-download-(data-download.php))
* [Password reset request (password-reset.php)](#password-reset-request-(password-reset.php))
* [Password reset (password.php)](#password-reset-(password.php))
* [Reconnect Garmin-Connect (reconnect.php)](#reconnect-garmin-connect-(reconnect.php))


Additionally, there is a [configuration file (config.php)](#configuration-file-(config.php)).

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

#### Registration (index.php)

#### OAuth-Callback (callback.php)

#### Data download (data-download.php)

#### Password reset request (password-reset.php)

#### Password reset (password.php)

#### Reconnect Garmin-Connect (reconnect.php)

#### Configuration file (config.php)
