Here is a very brief summary of Zend Framework ver 1.12 which can hopefully be of help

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

``Bootstrap.php`` defines what resources and components to intialise --- note that this is ``/application/Bootstrap.php/``, not ``/bootstrap.php``, which is the file used by [Vagrant](https://www.vagrantup.com/) to set up a local VM server. 
