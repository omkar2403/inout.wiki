Hello Everyone,

### Problem : 
After installation using any method, When user run this URL (http://localhost/inout/login.php) users are getting blank page in Mozilla Firefox Browser, and Http 500 error in Google Chrome.

### Solution:

The problem is with php. It works on php 5.6 so you have to switch php 7 to php 5.6

Execute the following command in terminal.

`sudo su`

[Enter Password]

`sudo a2dismod php7.0`

`sudo a2enmod php5.6`

`sudo service apache2 restart`

Thats all.

Have a good day.