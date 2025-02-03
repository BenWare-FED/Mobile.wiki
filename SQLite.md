SQL - Structure Query Language. Made up of databases that use tables

SQLite - Stores databases in files. Requires less things such as database management systems and database administrators.

Database - All databases have a primary key. The primary key values of two items will always be different

SQLite commands

**SELECT**: chose the column you want to see, type the column name exactly as it is in the table. * pulls all the columns

   **count**: keyword that can work with select. works as SELECT count(column name)

**FROM**: select the table you want to look through.

**WHERE**: used to set a condition. Should be tabbed below the main line. Can use python math symbols such as !=. Null needs to be specified or null will never appear.

   **LIKE**: Can be used with WHERE to find items. Use % to say anything can go before or after that point. _ means that should be one character either before or after depending on where the underscore is placed. Each underscore acts as a place holder. ex WHERE code LIKE "MT-%"

**ORDER by**: orders your results based off of given column

**GROUP BY**: groups the results by the given column