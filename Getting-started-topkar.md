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
