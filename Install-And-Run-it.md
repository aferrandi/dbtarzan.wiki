From version 0.97 it is possible to install DBTarzan as one executable file.

To install it:

1) Download dbTarzan_XXX.exe  file for Windows, the dbtarzan-XXX-one-jar.jar file for the other OSes. Copy the file to its directory.

2) Add a [JDBC driver jar file](http://www.sql-workbench.net/manual/jdbc-setup.html#jdbc-drivers), in the same directory, for the database you want to read.

3) Write a [connection.config file](The-database-connections-configuration-file) for your database and put it in the same directory.

4) Run the executable file. A double-click is good enough, some OSes look for the connection.config file in a different directory. 

dbTarzan runs on [Java 8](http://java.com/en/download/).

It works in these [environments](Tested-databases-and-operating-systems).