To export table + data

    mysqldump  -u root -p  Course > Course.sql

To export table only

    mysqldump  -u root -p -d Course > table_only.sql

To export data only

    mysqldump  -u root -p --no-create-info  Course  > data_only.sql

To import

    mysql -u root -p Course < Course.sql



How to add foreign key

https://www.youtube.com/watch?v=7HTAX0dfJqg
