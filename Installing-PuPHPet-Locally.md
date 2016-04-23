It took me a little bit to install PuPHPet locally so I just wanted to document what I had to do for anyone else.

You will need to install PHP and 'zip'. You need to run `composer install` after checking out the git repo. During the composer install, it will ask you to add a secret, just come up with some random letters. You can leave the cache and log dir as null. 

It comes with `php console` but if you don't want that, you need to go in to `/app/config/config_dev.yml` and change `toolbar: true` to `toolbar: false`

This is the config.yaml Nginx config which needs to be done for Symfony2 (I guess I could just create another document for how to use PuPHPet to config for Symfony projects).
http://symfony.com/doc/current/cookbook/configuration/web_server_configuration.html#nginx
```yaml
        nxv_xld539dkwlu:
            server_name: puphpet.dev
            server_aliases:
                - www.puphpet.dev
            www_root: /var/www/puphpet/web
            listen_port: '80'
            index_files:
                - index.html
                - index.htm
                - index.php
            client_max_body_size: 1m
            ssl: '0'
            ssl_cert: ''
            ssl_key: ''
            ssl_port: '443'
            ssl_protocols: ''
            ssl_ciphers: ''
            rewrite_to_https: '1'
            spdy: '1'
            locations:
                nxal_wcht53rtyukvg:
                    location: /
                    autoindex: 'off'
                    internal: 'false'
                    try_files:
                        - $uri /app.php$is_args$args
                    fastcgi: ''
                    fastcgi_index: ''
                    fastcgi_split_path: ''
                    proxy: ''
                    proxy_redirect: ''
                nxal_7o5d2mnhgfdj:
                    location: '~ ^/(app_dev|config)\.php(/|$)'
                    autoindex: 'off'
                    internal: 'false'
                    fastcgi: '127.0.0.1:9000'
                    fastcgi_index: app_dev.php
                    fastcgi_split_path: '^(.+\.php)(/.*)$'
                    fast_cgi_params_extra:
                        - 'SCRIPT_FILENAME  $realpath_root$fastcgi_script_name'
                        - 'DOCUMENT_ROOT $realpath_root'
                        - 'APP_ENV dev'
                    set:
                        - '$path_info $fastcgi_path_info'
                    proxy: ''
                    proxy_redirect: ''
                nxal_7adfnhgfdj:
                    location: '~ ^/app\.php(/|$)'
                    autoindex: 'off'
                    internal: 'true'
                    fastcgi: '127.0.0.1:9000'
                    fastcgi_index: app_dev.php
                    fastcgi_split_path: '^(.+\.php)(/.*)$'
                    fast_cgi_params_extra:
                        - 'SCRIPT_FILENAME  $realpath_root$fastcgi_script_name'
                        - 'DOCUMENT_ROOT $realpath_root'
                    set:
                        - '$path_info $fastcgi_path_info'
                    proxy: ''
                    proxy_redirect: ''
```

If you're using Apache, it's easy to just read that and translate it over to your config.yaml.

I think that's it. I'll try to setup a basic config.yaml so you can work on PuPHPet quickly and easily.