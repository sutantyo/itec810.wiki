Here is a very brief summary of Zend Framework ver 1.12 which can hopefully be of help

The Zend Framework (ZF1) has many loosely-coupled components that can be used independently of each other,
with Zend_Controller possibly being the most commonly used component. The codes in ZF1 are organised
in an MVC pattern, with the following structure

    root (itec810)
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

    php -i | grep "Loaded Configuration File"

``Bootstrap.php`` defines what resources and components to initialise --- note that this is ``application/Bootstrap.php/``, not ``bootstrap.php`` in the project root folder, which is the file used by [Vagrant](https://www.vagrantup.com/) to set up a local VM server (and will probably be removed once the code hits the live server).

The other important files are ``application.ini`` and ``general.php``, both in ``application/config`` directory, which we will discuss [WHERE???](???)

## Controllers and Views

The Zend framework URLs follow the scheme ``controller-name/action-name``. For example, on the main page's sidebar, under Administrator Menu, the link Manage Quizzes is mapped to ``public/admin/manage``. 
If you open ``application/controllers/AdminController.php``, you can see that there is 
a ``manageAction()`` function which is called when a user click on this link. 

The two basic controllers are the IndexController, which serves as the home page of the site, and ErrorController, which handles error messages. 

Views are written in plain PHP scripts. These scripts are found in ``application/views/scripts``, 
arranged in folders according to the controller. 4



