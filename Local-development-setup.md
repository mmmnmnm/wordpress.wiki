Notes: 
1. See hints here: https://github.com/lahmacunradio/liquidsoap/wiki/Local-development-environment-(install-instructions)
1. When Wordpress is installed (after first upping the docker images), make sure you set the appropriate table prefix (`$table_prefix`) in `wp-config.php` (in the root of the Wordpress instance in `wordpress` container), before you setup Wordpress (language and admin user settings). 
1. Import test DB now (see hints in first step). 