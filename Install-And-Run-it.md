dbTarzan is released as a zip because in this way by experience installing it creates many less problems than with setup files. 

To install it:

1) **Unzip** dbTarzan.zip in a directory.

2) Add a [JDBC driver jar file](http://www.sql-workbench.net/manual/jdbc-setup.html#jdbc-drivers), in the same directory, for the database you want to read.

3) Write a [connection.config file](The-database-connections-configuration-file) for your database and put it in the same directory.

4) Run the startDbTarzan **script** for your operating system (bat for Windows, sh for Unix-like)

dbTarzan runs on [Java 8](http://java.com/en/download/).

It works in these [environments](Tested-databases-and-operating-systems).