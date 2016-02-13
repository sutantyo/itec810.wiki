Here is a short tutorial on how Zend Frameworks work, based on its use in this project. For a more thorough guide, [you can start by reading the quick-start guide here](http://framework.zend.com/manual/1.11/en/learning.quickstart.html). Note that the project uses Zend Framework 1 (version 1.11.12 to be exact), as opposed to the newer Zend Framework 2 which is considerably different. 

Zend has many loosely-coupled components that can be used independently of each other,
with Zend_Controller possibly being the most commonly used component. The codes in Zend are organised
in an MVC pattern with the following structure:

    project root folder itec810)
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
since we are not going into too much depth. 

## Installation

I have included the Zend library in the repository in ``/library/Zend``. It is about 31 MB in size, but then this saves you time from having to look for it, and I figured it would have been faster to just delete the folder if it's not needed.

On both the test and production servers, Zend framework should already been installed and included by php globally via the file ``/etc/php.ini``, with the line
    
    include_path = ".:/var/www/zend/library"

If you cannot find ``php.ini``, to locate it you can use the command 

    php -i | grep "Loaded Configuration File"

``Bootstrap.php`` defines what resources and components to initialise --- note that this is ``application/Bootstrap.php/``, not ``bootstrap.php`` in the project root folder, which is the file used by [Vagrant](https://www.vagrantup.com/) to set up a local VM server (and will probably be removed once the code hits the live server).

The other important files are ``application.ini`` and ``general.php``, both in ``application/config`` directory. In ``application.ini``, you will find that several environments are defined, namely production, 
staging, testing, and development. The syntax ``[development : production]`` means that every settings under
production is also used (unless replaced) when in development environment. 

To set what environment you are working on, you need to modify ``index.php``, specifically
```php
defined('APPLICATION_ENV')
    || define('APPLICATION_ENV', (getenv('APPLICATION_ENV') ? getenv('APPLICATION_ENV') : 'development'));
```
from ``'development'`` to either ``'testing'`` or ``'production'``.

## Controllers and Views

The Zend framework URLs follow the scheme ``controller-name/action-name``. For example, on the main page's sidebar, under Administrator Menu, the link Manage Quizzes is mapped to ``public/admin/manage``. 
If you open ``application/controllers/AdminController.php``, you can see that there is 
a ``manageAction()`` function which is called when a user click on this link. 

The two basic controllers are the IndexController, which serves as the home page of the site, and ErrorController, which handles error messages. 

Views are written in plain PHP scripts, with extension phtml. 
These scripts are found in ``application/views/scripts``, 
arranged in folders based on the controller responsible for the view. The ``index`` folder for example
contains ``index.phtml`` which has the welcoming message. You should note that the view scripts
are not complete pages, but are instead fragments which can be injected to a master layout. 
The master layout itself can be found in ``application/layouts/scripts/layout.phtml``.

The most interesting part of this file is the second column of the content area:
```php    
    <div id="column-2">
	<?php
	    if( isset($this->msg) ) {
		echo "<div class='warning'>" . $this->msg . "</div>\n";
	    }
	?>
	<h1><?php echo $this->title; ?></h1>
	<?php
	    echo $this->layout()->content;
	?>
	<div style='height:30px'></div>
    </div>
```
In the above script, ``$this`` refers to an instance of Zend_View that is created by the controller (which also
assigns variables to it). For example, in IndexController.php, the function ``indexAction()`` has the line
```php
    $this->view->title = "Welcome to the Randomised Quiz System (RQS)";
```
therefore invoking ``$this->title`` inside layout.phtml gives the string title as above. 
Then the line ``$this->layout()->content;`` gives the contents of the view script, which in this case is the
file ``views/scripts/index/index.phtml``.

It is also possible to bypass the layout, and this is apparent in the action ``testquestiongenerationAction()`` in IndexController.php, with the line
```php
    $this->_helper->layout->disableLayout();
```

## Javascripts

The scripts and other assets (css and images) are stored in the folder ``public`` which is open to anyone. Scripts are inserted into a phtml file using the ``<script>`` tag, as per usual. The project uses jQuery.

An example of an AJAX call can be seen in ``public/js/editor.js``, where a POST request is made to 
``/question-template-editor/ajax``, i.e. the ``ajaxAction()`` function in QuestionTemplateEditor controller. 

```php
function ajaxAction(){
  $ajax = new Ajax_TemplateEditorProcessor();
  $res = $ajax->process($this->getRequest()->getPost());
  $this->_helper->json($res);
}
```
``Ajax_TemplateEditorProcessor`` is a class defined in ``application/Ajax/TemplateEditorProcessor.php``. Zend seems to have a loader feature that allows automatic namespacing, although I have not read this in depth [(you can read about it here)](http://framework.zend.com/manual/1.12/en/zend.loader.autoloader.html).
