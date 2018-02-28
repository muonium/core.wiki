# Requirements
- MySQL/MariaDB
- HTTPD Apache, 2.4 preferred
- PHP 5.6 / 7.0+

# Procedure
1. git clone https://github.com/muonium/core.git at the root of your configuration and create a folder called nova at the same level with core.git

--root

----/core

----/nova


2. create a database named "cloud"
3. create an user for the "cloud" database, give it all the privileges, and exec cloud.sql in the "cloud" db.
4. configure core/config/confDB.php like this:
```php
<?php
namespace config;
class confDB {
	const identDefaut = "muonium";
	const hostDefaut = "a.b.c.d"; //the ip of the database server, can be localhost/127.0.0.1
	const userDefaut = "user"; //mysql user who have the privileges on the DB "cloud"
	const passDefaut = "password"; //its password
	const bddDefaut = "cloud"; //the DB
};
?>
```
5. sign up at http://[...]:[...]/core/
6. go in the "cloud" database, and go in user_validation, delete the record
7. go at http://[...]:[...]/core/Logout
8. close the web browser tab, open a new one and login at http://[...]:[...]/core/
9. Normally, all is gonna be fine! ❤️ 

PS: enable mod_rewrite

# Installer

Our might want to install Muonium in an [easy way](https://github.com/muonium/install-core). Those scripts aren't tested often so maybe you'll get in trouble.