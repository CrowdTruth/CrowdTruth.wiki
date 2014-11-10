The Crowdtruth framework is a web application, which runs on a web server with a MongoDB database. It connects to other services (CrowdFlower and Amazon Mechanical Turk) via their application program interface (API). Crowdtruth has been developed using the Laravel PHP framework (PHP based) and a wide range of Javascript libraries.

In order to create a new instance of the framework (for development, or for your own data) you will require:
* A PHP enabled web server
* The Laravel framework
* A Mongo DB server
* The Crowdtruth framework source code.


# Installation
### 1. Install a Webserver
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
1. Download and install Composer from https://getcomposer.org

### Appendix A. Virtual Host Configuration 
```xml
<VirtualHost *:80>
	DocumentRoot "C:/<installation_folder>/www/crowdtruth/public"
	ServerName crowdtruth
	ServerAlias crowdtruth
</VirtualHost>
```