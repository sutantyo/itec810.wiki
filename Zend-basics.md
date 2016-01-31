Here is a brief tutorial on Zend Framework based on how it is used in this project. For a more general tutorial on Zend Framework, [read the quick-start guide here](http://framework.zend.com/manual/1.12/en/learning.quickstart.html).

The Zend Framework (ZF1) has many loosely-coupled components that can be used independently of each other,
with Zend_Controller possibly being the most commonly used component. The codes in ZF1 are organised
in an MVC pattern, with the following structure:

    root folder (itec810)
    |-- application
    |   |-- Bootstrap.php
    |   |-- controllers
    |   |-- models
    |   |-- views
    |   |-- configs
    |-- public
    |   |-- .htaccess
    |   |-- index.php
    |-- library
    |-- tests

The structure above is incomplete, as there are other folders which I did not list, but it should suffice
since we will only be making minor changes (for now). 

Zend framework should already been included in the project in ``/etc/php.ini``, which should have the line
    
    include_path = ".:/var/www/zend/library"

If you cannot find ``php.ini``, to locate it you can use the command 

    ``php -i | grep "Loaded Configuration File"`` 

``Bootstrap.php`` defines what resources and components to initialise --- note that this is ``/application/Bootstrap.php/``, not ``/bootstrap.php``, which is the file used by [Vagrant](https://www.vagrantup.com/) to set up a local VM server (which will probably be removed once the code hits the live server).


