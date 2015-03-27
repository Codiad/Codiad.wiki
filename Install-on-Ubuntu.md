This tutorial should demonstrate how to setup Codiad on a Ubuntu based system. Depending on your installation, some steps might not be required anymore. 

### HTTPD + PHP setup

    sudo apt-get install apache2
    sudo apt-get install php

    sudo service apache2 restart
    
### GIT setup

    sudo apt-get install git

### Install Codiad

Note: Ubuntu Versions < 13.10 are using ```/var/www/``` instead of ```/var/www/html/``` as default path


    sudo rm /var/www/html/
    sudo git clone https://github.com/Codiad/Codiad /var/www/html/
    sudo touch /var/www/html/config.php
    sudo chown www-data:www-data -R /var/www/html/

Open your installation with http://your-ip-adress/ and finish the installation. 