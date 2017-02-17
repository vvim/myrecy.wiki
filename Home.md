# How to duplicate MyRecy (including database and WordPress)

## p.e. to make a test environment for a site named *dvlspt.org*

Example: PRODUCTION environment is https://myrecy.dvlspt.org/, the TEST environment is https://myrecy.dvlspt.org/test/wordpress


*  backup all files


* backup all databases


* copy all WordPress-files from the PRODUCTION environment to the TEST environment


* change `wp-config.php` so that db-connection is *dvlspt_wptest* instead of *dvlspt_wp* (see diff with wp-config-bu.php)


* log into *dvlspt_wptest*, import the SQL from *dvlspt_wp* and change the first two rows in the table `wp_options` so that the WordPress environment does not load the PRODUCTION environment, but the TEST environment:

```sql
        `wp_options` VALUES (1,'siteurl','https://myrecy.dvlspt.org/' , 'yes'),(2,'home','https://myrecy.dvlspt.org/' , 'yes')
```

should become

```sql
        `wp_options` VALUES (1,'siteurl','https://myrecy.dvlspt.org/test/wordpress' , 'yes'),(2,'home','https://myrecy.dvlspt.org/test/wordpress' , 'yes')
```


* check if a `.htaccess` file is present at the root of the TEST environment. It should look as follows:

```apache
		<IfModule mod_rewrite.c>
		RewriteEngine On
		RewriteBase /test/wordpress/
		RewriteRule ^index\.php$ - [L]
		RewriteCond %{REQUEST_FILENAME} !-f
		RewriteCond %{REQUEST_FILENAME} !-d
		RewriteRule . /test/wordpress/index.php [L]
		</IfModule>
```

![alt text](https://upload.wikimedia.org/wikipedia/commons/thumb/d/dc/Icon_attention.svg/20px-Icon_attention.svg.png "Attention") __If your TEST environment is **not** `test/wordpress/`, you will have to change lines #3 and #7 of the `.htaccess` file accordingly.__


* now when a user surfs to the TEST environment, WordPress should behave accordingly.


* go to the `wp-content` folder and change the db-connection information so that the TEST database is being used instead of the PRODUCTION database:

```sh
      ~$ cd /home/dvlspt/domains/myrecy.dvlspt.be/public_html/test/wordpress/wp-content/themes/origami-myrecy/secure
      ~$ cp db_testing.php db.php 
```

