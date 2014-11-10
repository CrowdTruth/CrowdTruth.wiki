The CrowdTruth platform has several configuration options

# CrowdTruth Configuration
The CrowdTruth configuration file is located at `/app/config/config.php`. By default, the configuration contains the template directory location, the csv directory location and the selected crowdsourcing platforms.

In order to restrict the registration of new users, an invitation code can be set in the configuration file. Additionally, a demo invitation code can be set that allows users to view data. The code has to be a laravel hash.
```php
'invitationCode' => '',
'demoInvitationCode' => ''
```


# Database Configuration
In the `/app/config/database.dontrename.copy.php` file the configuration of the database location can be set. Change the filename to `database.php` and set the mongoDB username and password.