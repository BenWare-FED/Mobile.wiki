SQL - Structure Query Language. Made up of databases that use tables

SQLite - Stores databases in files. Requires less things such as database management systems and database administrators.

Database - All databases have a primary key. The primary key values of two items will always be different

SQLite commands

**SELECT**: chose the column you want to see, type the column name exactly as it is in the table. * pulls all the columns

* **count**: keyword that can work with select. works as SELECT count(column name)

**FROM**: select the table you want to look through.

**WHERE**: used to set a condition. Should be tabbed below the main line. Can use python math symbols such as !=. Null needs to be specified or null will never appear.

* **LIKE**: Can be used with WHERE to find items. Use % to say anything can go before or after that point. _ means that should be one character either before or after depending on where the underscore is placed. Each underscore acts as a place holder. ex WHERE code LIKE "MT-%". LIKE is not case sensitive so it can help you find things if capitalization varies across inputs.

**ORDER by**: orders your results based off of given column

**GROUP BY**: groups the results by the given column

**LEFT JOIN**: Used to combined the information from two tables. use by typing LEFT JOIN [table name]. Next line type ON [column that correlate table 1=column that correlates in table 2]. The syntax for the ON command is TableName.ColumnName. WHERE command can also be used after ON command. Do it on the next line and indented and syntax is WHERE TABLENAME.COLUMNNAME = "whatever you are looking for".


## Journaling

When a change is made it is written to the RAM and then it is written to the disk. Journaling creates temporary files (sqlite files will be name.ab-[3 letters] that hold the changes made in the event that the os shuts down before ram to disk transfer is made.