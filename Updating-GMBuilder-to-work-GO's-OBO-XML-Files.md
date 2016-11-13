1. Run xsd2db on the manually edited dtd file
2. Run godbpostprocessor.
3. Select .sql file and hbm file specified by the post processor. 
4. Build the .jar with the new sql and hbm files.
5. Replace godb.sql with the edited sql file.
6. Replace godb.jar with the new jar file.
7. Copy the contents of the new godb.sql file and replace the corresponding section in gmbuilder.sql with the new contents, excluding the sections at the beginning that alter the tables.
8. Create a new database and run the new gmbuilder.sql.
9. Run GMbuilder.