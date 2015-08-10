The CrowdTruth platform has several configuration options. This will allow you to setup the platform before [getting started](Getting-Started).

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
php artisan db:seed --class=SoftwareComponentSeeder
```

Furthermore, the following command needs to be ran to initialize the permissions:
```bash
php artisan db:seed --class=PermissionSeeder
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