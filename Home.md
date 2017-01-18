Welcome to the MySQL-SysCallUDF wiki!
# How to use mysyschar.cc ?
### Compile it:
So first you had to compile it. Before doing this, you had to install libmysqlclient-dev. If you don't, you will not be able to use MySQL's libraries.

Then just compile it with gcc like this:\n
`$> gcc -shared -o libmysyschar.so mysyschar.cc -fPIC`

It is important to start the ".so" file’s name with "lib" because some versions of MySQL need it. Then you must put the ".so" file in /usr/lib/mysql/plugin/ folder.

### Run MySQL:
Finally, open mysql client, and enter:\n
`mysql> CREATE FUNCTION mysyschar RETURNS STRING SONAME libmysyschar.so;`

To use it:\n
`mysql> select mysyschar("cmdline");`

!!! WARNING: If you haven't got the proper rights it can create connection (with mysql server) problems !!!

And to remove it:\n
`mysql> DROP FUNCTION mysyschar`

That's all :)