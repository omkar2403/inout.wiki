# Database connection error

> Not connected: Access denied for user 'root'@'localhost' (using password: YES)

## Cause
This is issue occurring because of user restriction for root.

## Solution
There are two solutions. One is modify root user (Which is risky) and second is to create new user.

I'm giving solution 2 that is how to create a new user for inout system.

### Please follow the instructions

Open Terminal

`sudo su`

[Enter Password]

`mysql -uroot -p`

[Enter Mysql Password]

`CREATE USER 'inout'@'%' IDENTIFIED BY 'password_here';`

Replace password_here with your own password

`GRANT ALL PRIVILEGES ON *.* TO 'inout'@'%' WITH GRANT OPTION;`

`FLUSH PRIVILEGES;`

`quit;`

And thats it. Now exit from sudo mode by entering `Exit` command.

Test your user by entering following command.

`mysql -uinout -p`

[Enter Password for Inout User mentioned above]

Note: Now edit dbconn.php in inout directory. Replace the username to inout and password to respected password.

Feel free to contact. Have a great day.

