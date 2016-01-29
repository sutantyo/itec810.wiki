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