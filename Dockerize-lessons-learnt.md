* **Update Docker on your machine (local too)!**
   * Otherwise you may bump into unexpected and mysterious errors such as "curl (6) cannot resolve host" which will result in failing plugin updates (basically no Internet connection for the Wordpress container) 
* **If you cannot install a plugin (an FTP login etc. window pops up instead of installing)**
   * Log in to the wordpress container and make sure that the `wp-content` folder has `www-data:www-data` ownership (instead of `root:root`)
* **If you're importing a database with non-default prefix**
   * Renaming the tables to the default name may break things. E.g., you may not be able to log in using the credentials stored in the destination database. 
* **Basic steps of importing a Wordpress instance to another environment (e.g., local):** 
   1. Start new (empty) Wordpress instance and initiate it. 
   2. Log into the database and delete all tables. Otherwise the import will not succeed. 
   3. Change the table prefix setting in `wp-config.php`.
   4. Import the destination database. 
   5. Change the `home` and `siteurl` values to the target domain (see [here](https://github.com/mmmnmnm/lahmacun/wiki/Local-development-environment-(install-instructions))). 
* **When updating the PHP version...**
   * Simply bump the version of the Docker image for the service corresponding to Wordpress (it will install a new PHP version). 
* **When updating the MYSQL version ...**
   * Use `mysqldump` to save the current database. 
   * Delete the named Docker volume corresponding to the database. 
   * Bump the version of the Docker image for the service corresponding to MYSQL. 
   * Start the services and import the dumped file into the (empty) database. 
