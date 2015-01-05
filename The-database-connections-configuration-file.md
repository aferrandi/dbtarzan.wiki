DBTarzan uses the configuration file **connections.config** to connect to databases.
The file contains a list of databases to connect to; for each database it specifies the JDBC parameters used to connect to the database.
The file is in JSON format.
An example of the file can be found [here](https://github.com/aferrandi/dbtarzan/blob/master/connections.config).
The structure of the file is a JSON vector of the following type of structure:

> {  
>  "jar": "...",  
>  "name": "<name of the database, as displayed in the dbtarzan database list>",    
>  "url": "_JDBC url to the database_",  
>  "driver": "_java class package+name to of the JDBC driver_",  
>  "user": "_user id to connect to the database_",  
>  password": "_password to connect to the database_"  
>}  