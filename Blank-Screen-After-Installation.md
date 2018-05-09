Hello Everyone,

### Problem : 
After installation using any method, When user run this URL (http://localhost/inout/login.php) users are getting blank page in Mozilla Firefox Browser, and Http 500 error in Google Chrome.

### Solution:

The problem is with file permission. Change the file permission and it'll work fine.

Execute the following command in terminal.

`sudo su`

[Enter Password]

`cd /usr/share/koha/opac/htdocs/`

`chmod -R 765 inout`


Then Reset the file permission for PDF files by entering following commands.[Optional]

`cd /inout/`

`chmod -R 766 cache/`

`chmod 777 pdfexport.php`

Thats all.

Have a good day.