Local 

1. In the folder ``application/configs/``, rename ``application.example.ini`` to ``application.ini`` and ``general.example.php`` to ``general.php``. You may want to change the db requirement under testing to quiz_db from quiz_db_test
2. Edited ``Vagrantfile``; from precise32 to hashicorp/precise32
3. Added /library/Zend folder (directly inside itec810/library/zend

4. The error log is in  /var/log/apache2

create debuglog.txt in /vagrant/library/My, with 777


5. test log in is foo/foo

6. mysql password for root is 'secret', run the two scripts that is inside the db directory, 000.sql, and 001.sql

mysql -uroot -p < 000.sql
mysql quiz_db -p < 001.sql


Server:

The error logs are located in /etc/httpd/logs/

1. git clone into iq folder, 
2. create /var/www/iq/application/configs/ folder and put application.ini and general.php inside this folder (use the live version)
3. create /var/www/iq/tmp, chown it to apache and give it 755 permission
4. replace /var/www/iq/application/models/Auth/ActiveDirectory.php with the live version
5. create /var/www/iq/library/My/debuglog.txt with 755 permission
6. give 755 permission /var/www/iq/xml/questions and all the files in it
