To install DBTarzan is very easy.
The only possible problem, as usual with databases, is to write the connection url to the database, but if you work already with the database it should be easy.
Here is how to install it:

1) From version 0.97 it is possible to install DBTarzan as one executable file. 
Download dbTarzan_XXX.exe  file for Windows, dbTarzan_X.XX_all.deb for debian based Linuxes or the dbtarzan-XXX-one-jar.jar file for the other OSes. Copy the file to its directory.

2) Add a [JDBC driver jar file](http://www.sql-workbench.net/manual/jdbc-setup.html#jdbc-drivers), in the same directory, for the database you want to read.

3) Run the executable file. A double-click is good enough.

4) Use the [connection editor](Connections-editor) to describe how DBTarzan can connect to the database.

5) Connect to your database and start to [explore it](Usage)

dbTarzan runs on [Java 8](http://java.com/en/download/).

It works in these [environments](Tested-databases-and-operating-systems).