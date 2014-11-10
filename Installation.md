The Crowdtruth framework is a web application, which runs on a web server with a MongoDB database. It connects to other services (CrowdFlower and Amazon Mechanical Turk) via their application program interface (API). Crowdtruth has been developed using the Laravel PHP framework (PHP based) and a wide range of Javascript libraries.

In order to create a new instance of the framework (for development, or for your own data) you will require:
* A PHP enabled web server
* The Laravel framework
* A Mongo DB server
* The Crowdtruth framework source code.


# Installation
### 1. Webserver
1. Download and install a webserver
  * For instance Apache, or try WAMP to get a webserver running quickly on Windows.
* Make sure rewrite_module and virtual hosts are enabled
  * For Apache on windows, edit `/bin/apache/apache*/conf/httpd.conf` and remove # from the beginning of the lines
`LoadModule rewrite_module modules/mod_rewrite.so` and `Include conf/extra/httpd-vhosts.conf`
* Create a virtual host for your application
  * For Apache on Windows, edit `/bin/apache/apache*/conf/extra/httpd-vhosts.conf` and include the code in Appendix A.
  * On Windows, edit your hosts file at `C:\Windows\System32\drivers\etc\hosts` to include: `127.0.0.1   	crowdtruth`. This tells your computer that when connections made to http://crowdtruth should be resolved to IP 127.0.0.1 (localhost).
* Restart Apache.

### 2. Composer
1. Download and install Composer from [GetComposer.org](https://getcomposer.org)

### 3. CrowdTruth
1. Download the latest stable version of [CrowdTruth](https://github.com/CrowdTruth/CrowdTruth/releases/latest)
*. Put the source code of CrowdTruth in your `/www/` folder

### 4. Run Composer
1. Run `composer update` from your CrowdTruth installation directory

### 5. MongoDB
1. Download and Install [MongoDB](http://www.mongodb.org/downloads)
* Start MongoDB
  * On Windows, open a command prompt and browse to `C:\Program Files\MongoDB 2.6 Standard\bin`. Create a directory for your database: `mkdir c:\data`. Start the mongod service using that data directory with: `mongod.exe --dbpath c:\data`. If you close the window MongoDB will stop.

### 6. PHP MongoDB
1. Download the [MongoDB PHP extension](http://php.net/manual/en/mongo.installation.php)
  * Extract `php_mongo-1.5.5-5.5-vc11.dll` (or x86_64 for 64bit) to `/bin/php/php5.5.12/ext/` and rename it to `php_mongo.dll`.
* Add the following line to your `php.ini` configuration file: `extension=php_mongo.dll`
* Restart your webserver

### 7. Configuration
1. Change the [[configuration]] of your CrowdTruth instance.

### Appendix A. Virtual Host Configuration 
```xml
<VirtualHost *:80>
	DocumentRoot "C:/<installation_folder>/www/crowdtruth/public"
	ServerName crowdtruth
	ServerAlias crowdtruth
</VirtualHost>
```