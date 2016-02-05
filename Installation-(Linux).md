The Crowdtruth framework is a web application, which runs on a web server with a MongoDB database. It connects to other services (CrowdFlower and Amazon Mechanical Turk) via their application program interface (API). Crowdtruth has been developed using the Laravel PHP framework (PHP based) and a wide range of tools:

<p align='center'>
<img src='http://crowdtruth.org/images/laravel.jpg' height='80' /> <img src='http://crowdtruth.org/images/php.png' height='60' /> <img src='http://crowdtruth.org/images/mongodb.jpeg' height='60' /> <img src='http://crowdtruth.org/images/jquery.png' height='60' /> <img src='http://crowdtruth.org/images/bootstrap.png' height='60' />  <img src='http://crowdtruth.org/images/python.png' height='60' /></p>

In the following installation guide, we will walk you through the installation of the following items:
* A PHP enabled web server
* The Laravel framework using composer
* A Mongo DB server
* CrowdTruth

# Installation guidelines
### Step 1. Setting up the server
This guide is made for Debian and has been tested on Debian 8.3. Initial setup requires the following packages (available through `apt-get`):
* apache2 (Webserver)
* mongodb (Database)
* php5 (PHP interpreter)
* php5-mongo (Mongodb library for PHP)
* curl (For retrieving files)
* php5-curl (Curl library for PHP)
* git (Version control)
* php5-mcrypt (Crypto library for PHP)
* vim (Text editor)
This will result in the following installation command:  
`apt-get install apache2 mongodb php5 php5-mongo curl php5-curl git php5-mcrypt vim`

### Step 2. Setting up the webserver
1. Enable mod_rewrite in php  
`ln -s /etc/apache2/mods-available/rewrite.load /etc/apache2/mods-enabled/rewrite.load`
2. Configure the apache server. The default location for the config file is /etc/apache2/sites-enabled/000-default.conf, edit this file with vim:  `vim /etc/apache2/sites-enabled/000-default.conf`. Delete the contents of this file and insert the following:  
`    <VirtualHost *:80>`   
    `        DocumentRoot /var/www/CrowdTruth/public`    
`        ServerName crowdtruth`    
`        ServerAlias crowdtruth`    
`        <Directory /var/www/CrowdTruth/public>`    
`            AllowOverride All`    
`        </Directory>`    
`    </VirtualHost>`    
This points the root of the webserver to the (to be created) CrowdTruth directory and enables redirection through a `.htaccess` file.

### Step 3. Setting up MongoDB
1. Make up a Databasename, Username and password. In this example we will use `CrowdTruth` for the database name, `ctuser` for the username and `ctpass` for the password.
2. Add the new user to MongoDB:  
`mongo admin --eval "db.getSiblingDB('CrowdTruth').addUser('ctuser', 'ctpass')"`

### Step 4. Getting and installing CrowdTruth
1. Go to your www folder: `cd /var/www/`
2. Clone Crowdtruth into this folder using git:  
`git clone https://github.com/CrowdTruth/CrowdTruth.git`
3. Put Composer in the CrowdTruth directory:  
`cd CrowdTruth`  
`curl -sS https://getcomposer.org/installer | php -- --filename=composer`
4. Install CrowdTruth using composer:  (This might take a while)
`php composer update`
5. Set up the data base in CrowdTruth by editing the database configuration file:
`vim app/config/database.dontrename.copy.php`  
Find the line containing `'CrowdWatson' => array(`. This should be around line number 86. Edit the values below this line to correspond to the settings you chose in step 3.2.
6. Copy the file to a new file:  
`cp app/config/database.dontrename.copy.php app/config/database.php`
7. Change ownership of the files so the webserver can user them. First go to your root: `cd /var/www/CrowdTruth` and then apply ownership: `chown -R www-data:www-data .`
8. Seed the database. First go to your CT root: `cd /var/www/CrowdTruth` then run:  
`php artisan db:seed --class=DatabaseSeeder`

# Getting Started
Now that you are done configuring CrowdTruth, continue with the guide for [getting started](Getting-Started).

    