## Randomised Programming Quiz wiki

The project was written using Zend Framework 1 (ZF1). Note that there are major differences between Zend Framework 1 and the newer Zend Framework 2, particularly in the directory structure, so if you are completely new to Zend framework, make sure you read the guide for Version 1. [The quickstart guide for ZF1 can be found here](
http://framework.zend.com/manual/1.12/en/learning.quickstart.html)

The project is hosted on www.iq.science.mq.edu.au at the time of this writing. To access the server, you need to ssh to iq-vm.science.mq.edu.au (you need to contact ScienceIT go gain access). There is also a test server, accessible via ssh on iq-vm-testing.science.mq.edu.au (ip address 10.15.224.74) which you can use as a playground before going live. The test server has no security certificate nor domain name attached to it, and you also need to be connected to Macquarie's internal network to access it (e.g. via VPN).

The project itself is a fork from ...

One major change:

rename public/index.php to index-development.php, index-testing.php, and index-production.php, while untracking the index.php

