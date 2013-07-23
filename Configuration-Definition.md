On this page we develop our new Configuration Definition. Discussion started in #100.


***

* provider
    * **[local]**
    * foldertype
    * name
    * ip
    * memory
    * port_forwards[]
* server
    * packages
        * git
        * build-essentials
        * vim
* webserver
    * apache
        * modules
            * mod_rewrite
    * nginx
* language
    * php
        * modules
            * xdebug
            * pecl
                * pecl_http
    * python
    * ruby
    * node.js
* database
    * mysql
    * postgresql
    * mongodb


