# Configurations
Set the IP of ubuntu servers with the following IP: u1= 10.0.5.110 u2=10.0.5.111

Change the haproxy configurations so the servers are set to the u1 and u2 IPs.

On u1 and u2 you need to add the following steps.

Start off with installing the following: 

``sudo apt-get install apache2 mysql-server php php-mysql libapache2-mod-php php-xml php-mbstring``

_Do this on each of the computers_

To download MediaWiki do the following:

``cd /tmp/ && wget https://releases.wikimedia.org/mediawiki/1.35/mediawiki-1.35.0.tar.gz``

``tar -xvzf /tmp/mediawiki-*.tar.gz``

``sudo mkdir /var/lib/mediawiki``

``sudo mv mediawiki-*/* /var/www/html/mediawiki``

The following command give permission to the directory path:

``sudo chown -R 755:www-data /var/www/html/``

Create the Database on both u1 and u2. In this project I used SEC440 as the database name:

``sudo mysql -u root -p``

``CREATE DATABASE SEC440;``

``CREATE USER 'mediawikiuser'@'localhost' IDENTIFIED BY 'new_password_here';``

``GRANT ALL ON mediawiki.* TO 'mediawikiuser'@'localhost' IDENTIFIED BY 'user_password_here';``

``FLUSH PRIVILEGES;``

``EXIT;``

Next we need to set the the configuration file for mediawiki so that the page can load:

``sudo nano /etc/apache2/sites-available/mediawiki.conf``

Inside the file add the following, replace the servername and Alias with the server you are currently on.

``<VirtualHost *:80>``

     ServerAdmin admin@example.com

     DocumentRoot /var/www/html/mediawiki/

     ServerName example.com

     ServerAlias www.example.com

     ErrorLog ${APACHE_LOG_DIR}/error.log

     CustomLog ${APACHE_LOG_DIR}/access.log combined

``</VirtualHost>``

Once that is completed you need to do the following. Enable the mediawiki.conf and disable the default apache index.

``sudo a2ensite mediawiki.conf``

``sudo a2dissite 000-default.conf``

Restart the apache service then go to the media wiki page through the virtual ip address.

Do to set up and make sure you set the database name to be the database you created for it. then and the username and password to access that database.

# How to set the master and slave servers.

To start first open up the mysql configuration file on the first server. under the [mysqld] section set add the following:

``server-id               = 1``

``log_bin                 = /var/log/mysql/mysql-bin.log``

Then restart the mysql service. Next open up Mysql and log in. You need to give permission for the secondary server. Make sure to use the account created above for easy connection.

``GRANT REPLICATION SLAVE ON *.* TO 'slave_user'@'%' IDENTIFIED BY 'password';``

Then flush privileges:

``FLUSH PRIVILEGES;``

Set the database to the database you use for mediawiki:

``USE SEC440;``

``FLUSH TABLES WITH READ LOCK;``

``SHOW MASTER STATUS;``

It will show a table which will show the name of the mysql-bin file which should be named mysql-bin.000001. The next important part will be the 'Position'. Remember the number for later.

**MAKE SURE YOU SWAP TABS FOR THIS NEXT PART(CTRL + ALT + F2)**

``mysqldump -u root -p --opt SEC440 > SEC440.sql``

Swap back to the first tab and unlock the tables with ``UNLOCK TABLES;`` then exit mysql.

You are going to need to send the SEC440.sql file to u2. Use scp to send the file from u1 to u2. Then use the following command to add the database to the mysql.

``mysql -u root -p SEC440 < SEC440.sql``

Go into the configuration file of the mysql on u2 and set the server id to 2. Add the following lines.

``relay-log               = /var/log/mysql/mysql-relay-bin.log``

``log_bin                 = /var/log/mysql/mysql-bin.log``

``binlog_do_db            = newdatabase``

restart mysql service.

Next add the following command while inside mysql as root(or user with privilege's). It is important to set the following info to what you had before the MASTER_LOG_POS is important that it matches or else it will not work with the redundacy.

``CHANGE MASTER TO MASTER_HOST='12.34.56.789',MASTER_USER='slave_user', MASTER_PASSWORD='password', MASTER_LOG_FILE='mysql-bin.000001', MASTER_LOG_POS=  your_pos_number;``

Finally start the slave server.

``START SLAVE;``

Make sure that you add the LocalSettings.php to both u1 and u2's mediawiki directory. (/var/www/html/mediawiki/) If the set up prompts you for a upgrade code you can find it inside the LocalSettings.php. After that the servers should be properlly setup and responding.

# Reflection
This project has caused some confusion when initially adding the redundacy. Even though I eventually got it working I had to repeat the flush table part of the master server set up twice because I forgot to restart mysql before I sent the file to the secondary server. Further more getting the redundancy working was a great feeling after the secondary server's mysql went down. I had misspelled relay to realy and as a result it killed mysql. Always quadruple check your code!