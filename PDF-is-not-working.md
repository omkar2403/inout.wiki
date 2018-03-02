### PDF is not working on some systems

In the LAN pdf generator is not working. PDF generator are using the directory "cache" present in the "inout" directory. This directory should have full access/permission. Follow the steps to give permission.

Open terminal in inout directory and type following commands.

`sudo su`

[Enter Password]

`chmod 777 -R cache`

`chmod 777 pdfexport.php`

`exit`

And you are ready to Rock and Roll.

Have a good day.