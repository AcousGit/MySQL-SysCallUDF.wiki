# Introduction:

To start, let's say that SQL injections aren’t security threats due to DBMS. In fact the main reason of this kind of threat is a wrong management of input/output by the Web application. As such, it is up to you to secure your application ^^ (easier said than done).

SQLmap is a tool created by Bernardo Damele and Miroslav Stampa. It is coded in Python and allows the users to automate SQL injections. SQLmap works on different DBMS such as: MySQL, Oracle, PostgreSQL, Microsoft SQL server, Microsoft access, SQLite, Firebird, Sybase and SAP MaxDB. Here we will mostly talk about MySQL
SQLmap's organisation

plugins: modules for specific DBMS.
Shell: stagers and backdoors writen in php, jsp et asp.
Xml: queries et payloads (there is the knowledge of SQLmap ^^).
REM : SQLmap can use Métasploit.

# I- Dumping databases:
## 1- Basic injections:
### a- UNION injections:
### b- Error injections:
## 2- Almost blind injections:
## 3- Blind injections:

# II- System calls: