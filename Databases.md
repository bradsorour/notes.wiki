# MySQL

### Check the number of database connections:

To check the number of database connections, you can run the show status command (once logged in).

`mysql --user=root --password=administrator`

then

`mysql> show status like '%onn%'`