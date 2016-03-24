The Crowdtruth framework is a web application, which runs on a web server with a MongoDB database. It connects to other services (CrowdFlower and Amazon Mechanical Turk) via their application program interface (API). Crowdtruth has been developed using the Laravel PHP framework (PHP based) and a wide range of tools:

<p align='center'>
<img src='http://crowdtruth.org/images/laravel.jpg' height='80' /> <img src='http://crowdtruth.org/images/php.png' height='60' /> <img src='http://crowdtruth.org/images/mongodb.jpeg' height='60' /> <img src='http://crowdtruth.org/images/jquery.png' height='60' /> <img src='http://crowdtruth.org/images/bootstrap.png' height='60' />  <img src='http://crowdtruth.org/images/python.png' height='60' /></p>

In the following installation guide, we will walk you through the installation of the following items:
* A PHP enabled web server
* The Laravel framework using composer
* A Mongo DB server
* CrowdTruth


# Installation guidelines
### Step 1. Install a Webserver
1. Download and install a webserver. 
For instance Apache, or try WAMP to get a webserver running quickly on Windows.
2. Make sure rewrite_module and virtual hosts are enabled
For Apache on windows, edit `/bin/apache/apache*/conf/httpd.conf` and remove # from the beginning of the lines
`LoadModule rewrite_module modules/mod_rewrite.so` and `Include conf/extra/httpd-vhosts.conf`
3. Create a virtual host for your application
For Apache on Windows, edit `/bin/apache/apache*/conf/extra/httpd-vhosts.conf` and include the following code `<VirtualHost *:80>
	DocumentRoot "C:/<installation_folder>/www/crowdtruth/public"
	ServerName crowdtruth
	ServerAlias crowdtruth
    </VirtualHost>`
4. On Windows, edit your hosts file at `C:\Windows\System32\drivers\etc\hosts` to include: `127.0.0.1   	crowdtruth`. This tells your computer that when connections made to http://crowdtruth should be resolved to IP 127.0.0.1 (localhost).
5. Restart Apache

### Step 2. Install Composer
Composer is a tool for dependency management in PHP. It will install the dependent
libraries of CrowdTruth for you.
- Download and install [Composer](https://getcomposer.org)

### Step 3. Download CrowdTruth
1. Download the latest stable version of [CrowdTruth](https://github.com/CrowdTruth/CrowdTruth/releases/latest)
* Put the source code of CrowdTruth in your `/www/` folder

### Step 4. Install Laravel using Composer
Composer is a tool for dependency management in PHP. It will install the dependent
libraries of CrowdTruth now for you.
- Run `composer update` from your CrowdTruth installation directory

### Step 5. Install MongoDB
1. Download and Install [MongoDB](http://www.mongodb.org/downloads)
* (Optional): A useful tool for inspecting and exploring your MongoDB instance is [Robomongo](http://robomongo.org/). 
* Start MongoDB
  * On Windows, open a command prompt and browse to `C:\Program Files\MongoDB\server\3.2\bin`. Create a directory for your database: `mkdir c:\data`. 
    * For 32 bit MongoDB: 
  Start the mongod service using that data directory with: ` mongod.exe --storageEngine=mmapv1 --dbpath c:\data`. 
    * For 64 bit MongoDB:
  Start the mongod service using that data directory with: ` mongod.exe --dbpath c:\data`. 
  * If you close the window MongoDB will stop.

### Step 6. Install PHP MongoDB
1. Download the [MongoDB PHP extension](http://php.net/manual/en/mongo.installation.php)
  * Extract `php_mongo-<version>-vc11.dll` (or x86_64 for 64bit) to `/bin/php/php<version>/ext/` and rename it to `php_mongo.dll`.
* Add the following line to your `php.ini` configuration file: `extension=php_mongo.dll`
* Restart your webserver


# CrowdTruth Configuration
The CrowdTruth configuration file is located at `/app/config/config.php`. By default, the configuration contains the template directory location, the csv directory location and the selected crowdsourcing platforms.

In order to restrict the registration of new users, an invitation code can be set in the configuration file. Additionally, a demo invitation code can be set that allows users to view data. The code has to be a laravel hash.
```php
'invitationCode' => '',
'demoInvitationCode' => ''
```

# Database Configuration
In the `/app/config/database.dontrename.copy.php` file the configuration of the database location can be set. If you already set your mongoDB username and password, change the filename above to `database.php` with this information:

```php
'CrowdWatson' => array(
		    'driver'   => 'mongodb',
		    'host'     => 'crowdtruth.org',
		    'port'     => 27017,
		    'username' => USER,
		    'password' => PASSWORD,
		    'database' => DATABASE
		),
```

# Adding Software Components
In order for the platform to use the platform-specific software components (e.g. file uploader, media pre-processing, media search), these components need to be registered in the platform. By default, the CrowdTruth platform does not contain any software agents or software components. These currently need to be added manually.

To add all software agents to the database, run this command from your installation folder:
```bash
php artisan db:seed --class=DatabaseSeeder
```

You can also add them by editing the database yourself, with the help of [Robomongo](http://robomongo.org/).

First add the following document to the `softwareAgents` collection:
```JSON
{
    "_id" : "batchcreator",
    "label" : "This component is used for creating batches with units etc.",
    "updated_at" : ISODate("2014-05-22T18:01:25.054Z"),
    "created_at" : ISODate("2014-05-22T18:01:25.054Z")
}
{
    "_id" : "fileuploader",
    "label" : "This component is used for storing files as documents within MongoDB",
    "updated_at" : ISODate("2014-05-28T09:43:25.432Z"),
    "created_at" : ISODate("2014-05-28T09:43:25.432Z")
}
```

Next, add the following document to the `softwarecomponents` collection:
```JSON
{
    "_id" : "textsentencepreprocessor",
    "label" : "This component is used for storing files as documents within MongoDB",
    "domains" : [],
    "updated_at" : ISODate("2014-09-02T11:17:57.140Z"),
    "created_at" : ISODate("2014-09-02T11:17:57.140Z")
}
{
    "_id" : "fileuploader",
    "created_at" : ISODate("2014-05-28T09:43:25.432Z"),
    "domains" : {
        "domain_type_opendomain" : {
            "name" : "Open Domain",
            "file_formats" : [ 
                "file_format_text"
            ],
            "document_types" : [ 
                "Terms", 
                "Passages"
            ]
        }
    },
    "label" : "This component is used for storing files as documents within MongoDB",
    "updated_at" : ISODate("2014-09-02T11:18:13.037Z")
}
```

# Getting Started
Now that you are done configuring CrowdTruth, continue with the guide for [getting started](Getting-Started).