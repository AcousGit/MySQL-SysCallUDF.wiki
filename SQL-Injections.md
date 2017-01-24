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
Here, the results of your search are directly shown in the server answers.
For example, think of a form which allows you to join an id. 
When you enter a number (let's enter 1) the server answers:
`first_name=fist_name1`  ;  `last_name=last_name1`

A useful way to dump databases is to use `UNION` instruction (be careful, you had to respect output dimensions).
For example, If you enter in the form: 
> `1' UNION select first_name,password from users --` 

you get:

`first_name: user1`  ;  **`last_name: user1_pass`**

`first_name: user2`  ;  **`last_name: user2_pass`**

REM: 
+ "-- " (notice the space at the end) is really important. It is use to comment SQL code. Here, we use it to avoid errors due to the rest of the default SQL query that the server sends.
+ If you don't care about the first_name field, you can inject:
`1' UNION select NULL,password from users -- `


### b- Error injections:
## 2- Almost blind injections:
## 3- Blind injections:

# II- System calls: