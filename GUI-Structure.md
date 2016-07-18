![Window Commented](/aferrandi/dbtarzan/blob/master/doc/windowCommented.jpeg)

1. The **databases** list, as read from the configuration. When you open a database, a new database tab is added.
2. The **tables** list for the selected database. When you open a table, a new [table tab](Table-tab-tag) is added.
3. The **table rows** in a table tab. 
4. The **foreign keys** in a table tab. Selecting some table rows and double-clicking in a foreign key, a new table tab is added with the rows in the related table connected to the selected rows.
5. The **where clause** in a table tab. Writing an SQL where clause a new table tab is added with the result of filtering the original table with the clause.
6. The **errors** that are displayed when something goes wrong, together with other log: wrong where clause, problems connecting to a database. 

Under the table tab there is a **progress bar**. It progresses when table rows have been loaded and when foreign keys have been loaded.

To copy the SQL query of a table tab to the clipboard, right click on the tab text and click on the menu "Copy SQL to clipboard":

![Copy SQL to clipboard](https://github.com/aferrandi/dbtarzan/blob/master/doc/copysql.png)

To copy a **log/error message** to the clipboard, right click on the log text and click on the menu "Copy message to clipboard":

![Copy message to clipboard](https://github.com/aferrandi/dbtarzan/blob/master/doc/copymessage.png)

To copy some rows of a **table**, select the rows, right click on them and click on the menu "Copy selection to clipboard".





