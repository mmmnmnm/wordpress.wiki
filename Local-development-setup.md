Steps to follow: 
1. Clone/checkout repo. 
1. Create `nginx-conf/nginx.conf` by copying `nginx-conf/nginx.conf.template` and remove domain and https (port 443) clauses (or ask for a copy from your mates). 
1. Call `docker-compose up` in root of repo. 
1. Add line `$table_prefix = ‘wp_spielplacc’` in `wp-config.php` in the root of the WordPress installation (for that: log into the `wordpress` container via `docker-compose wordpress web /bin/bash`).
1. Go to `localhost` in browser and follow the steps to install WordPress and create your user as you use it on the actual site.   
1. Log into WordPress and install _The Events Calendar_ plugin plugin (note: you may need to update WordPress before that). 
1. Import test DB (see here https://github.com/lahmacunradio/liquidsoap/wiki/Local-development-environment-(install-instructions)). 
1. Happy coding!