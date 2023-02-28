see [Getting started Dictorpus](https://github.com/componavt/dictorpus/wiki/Getting-started-Dictorpus)

# Introduction #

Windows: Open file `httpd.conf`
```
gvim "C:\w\Apache Software Foundation\Apache2.2\conf\httpd.conf" 
```
Add the following text to `httpd.conf` (`/etc/apache2/sites-available/topkar.conf` in Ubuntu):
```
<VirtualHost *:80>
    ServerName local.topkar.com

    ServerAdmin webmaster@localhost
    DocumentRoot "c:/all/projects/git/topkar/public"
#    DocumentRoot "/data/all/projects/git/topkar/public"

    DirectoryIndex index.php index.html index.htm

    <Directory "c:/all/projects/git/topkar/public">
        Options Indexes FollowSymLinks
        AllowOverride all
        Require all granted
    </Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

### .env  ###
Open the folder ./topkar, 
copy the file with settings [`.env.example`](https://github.com/componavt/topkar/blob/master/.env.example) to `.env`

Replace `topkar_pass` by your password:
```
DB_DATABASE=topkar
DB_USERNAME=topkar_user
DB_PASSWORD=topkar_pass
```

### Grant privilegies ###

Topkar works with one user in MySQL:
  * **DB_USERNAME** can edit the database.

Add this user to the MySQL database. Grant privileges at database levels. Open MySQL command-line and run commands:
```
mysql>
DROP user 'topkar_user'@'localhost';
CREATE USER 'topkar_user'@'localhost' IDENTIFIED BY 'topkar_pass';
ALTER USER 'topkar_user'@'localhost' IDENTIFIED BY 'topkar_pass';
GRANT SELECT, INSERT, UPDATE, CREATE, DELETE, INDEX ON topkar.* To 'topkar_user'@'localhost';
FLUSH PRIVILEGES;
```

See [Grant privilegies](https://github.com/componavt/piwidict/wiki/Getting-started-Piwidict#grant-privilegies) in Piwidict project.

If there is a problem with MySQL root password, see [this article](https://askubuntu.com/a/1065612/493153).

### Source data into database ###
```
mysql>
CREATE DATABASE topkar;
USE topkar;
SOURCE C:/all/projects/git/toponym/topkar.addon/topkardb-20230227.sql
```


 