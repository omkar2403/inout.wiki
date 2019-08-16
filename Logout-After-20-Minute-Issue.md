## Solution

You have to change default session time in php.ini file.

To Open the file.

`sudo nano /etc/php/5.6/apache2/php.ini`

[Enter password]

A text editor will open. To find variable `session.gc_maxlifetime` Press Ctrl + W and paste this variable then press ENTER.

It'll find the `session.gc_maxlifetime`.In front of that the default value is 1440 second that is 24 Minutes.

Change this value to 7200 that is 2 hours.

After changing values Press Ctrl + O then ENTER. It'll save the file. Then exit by Pressing Ctrl + X.

Hope this will helpful for you.

Thank you.

Feel free to contact us.