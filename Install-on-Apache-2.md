This tutorial should demonstrate how to setup Codiad on an Apache based system. Depending on your installation, some steps might not be required anymore. 

### Install Codiad

- Simply place the contents of the system in a web accessible folder
- Ensure that the system has write capabilities according to mentioned files and folders

### Apache 2 

Open your configuration file, normally located at ```/etc/apache2/sites-available/default```

```
<VirtualHost *:80>
        DocumentRoot /var/www
        <Directory />
                Options -Indexes FollowSymLinks MultiViews
        </Directory>
        
        # If you want to disable php execution in your workspace, remove the comments
        #<DirectoryMatch "^.+/workspace">
        #        AllowOverride None
        #        Options -Execcgi -Indexes -FollowSymLinks -MultiViews
        #        RemoveHandler .php .phtml .php3 .php4 .php5 .cgi .htaccess
        #        Addhandler text/plain .php .phtml .php3 .php4 .php5 .cgi .htaccess
        #        php_admin_flag engine off
        #        Deny from all
        #</DirectoryMatch>
</VirtualHost>
```

Open your installation with http://your-ip-adress/ and finish the installation. 