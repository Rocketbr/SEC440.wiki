# This will be the github tab on the federated Identity project.

Here is the video of the project: [Video link here](https://drive.google.com/file/d/1eL_K7n2q80sPAZ4BsTtzmfwkuj-uB3zV/view?usp=sharing)

To start I will include all of the commands that I needed to use in order to complete this project.

First lets start with getting the ubuntu 20.04 server setup. Run the following commands to get started.

`sudo apt update`

`sudo apt install apache2 php libapache2-mod-php mariadb-server mariadb-client php-mysql`

`sudo apt-get install php libapache2-mod-php php-mysql php-curl php-gd php-json php-zip php-mbstring` *This was the command that I forgot to add in my setup that kept my device from being about the launch the page.*

Now let's set up the mysql application for this project. The database is very simplistic in its design so it should be very easy to do.

`sudo mysql_secure_installation`

Give it a root password and say Y for all the other questions. Then open up mysql and start the following.

`CREATE DATABASE wordpress_db;`

`CREATE USER 'wordpress_user'@'localhost' IDENTIFIED BY 'my_password';`

`GRANT ALL PRIVILEGES ON wordpress_db.* to wordpress_user@'localhost';`

`FLUSH PRIVILEGES;`

`exit`

Now that mysql is set up we need to add wordpress and fix apache to only show our wordpress page.

First we need to make a copy of the default page and name it wordpress.
`sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/wordpress.conf`

Next we will enable wordpress config file.
`sudo nano /etc/apache2/sites-available/wordpress.conf`

Change the DocumentRoot to the location of your wordpress. By default it will be /var/www/html/. You can if you want make the wordpress file location inside /var/www/html/wordpress if you want.
`DocumentRoot /var/www/wordpress`

Next we will be making the server name for the page. This acts as the URL that we use in order to connect however because we are using AWS in this we will set it to be localhost. This uses the default hostname of the page.

`ServerName localhost`

Now we need to enable wordpress page and disable the default page.

`sudo a2ensite wordpress.conf`

`sudo a2dissite 000-default.conf`

Now restart apache2

`sudo systemctl reload apache2`


# Downloading Wordpress

To download wordpress do the following:

`wget -O /tmp/wordpress.tar.gz https://wordpress.org/latest.tar.gz`

`sudo tar -xzvf /tmp/wordpress.tar.gz -C /var/www`

`sudo chown -R www-data.www-data /var/www/wordpress` This will allow apache2 to view the page and access it.

Now we can connect to the page itself by using the hostname given by AWS it would most likely start with ec-ip-of-the-server.com

Once connected to the page configure the connect of the wordpress page to the database. To do this you will have to add the information of the database, the username on the database, and the password of the user. So in this example the database's name is wordpress_db and username is wordpress_user. Once this is configured the page should load and you should set a username and password for the page. *When I got to this point I had to manually add the config file of the connection to the wordpress directory so that it could connect to the database. the file's name was wp-config.conf

# Setting up Oauth Privileges Sign in

Go to the plugins tab in the dashboard of wordpress and go to add new sub section. In the keyword type 'miniorange sign on' then click and install the MiniOrange option with 'Oauth single sign on'.

Go to the plugin configuration for the MiniOrange plugin and you should see a tab Configure OAuth. The first tab should include a drop down for the third party that you would wish to use. In this example we will use google. Click the drop down option for google.

First thing we will need to add is a the authorized endpoint of the third party. in your example it will be https://www.google.com/api/v1/authorize and next we need to include the access token endpoint and the secret of the account. Once these are added you should be able to sign in to your wordpress application while using the third party login!

### Reflection

Now on my project I ran into a ton of problems that stopped me from completing the project. For example at first I did not have the all the files that php needed in order to show the webpage. Also I didnt seem to add a the security group for http port 80 when setting up the AWS. Once I got it up and running my AWS did not connect to the database so I had to add the configuration file myself. Luckily once that was done the server did work and page loaded. Now the video does not include the recording third party login working. I wish I could include this however the page askes for the FTP hostname, username, and password. From what I found and know this is VERY risky to do and no one else had this problem. Now I know how to get the plugin to work however I do not want to trust the problems of the credentials getting leaked. 