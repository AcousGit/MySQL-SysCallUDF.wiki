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
`1' UNION select NULL,password from users -- `.


### b- Error injections:
## 2- Almost blind injections:
Here, server’s answers didn’t give any data from the database back. However, it is not totally blind because you can see in the answer if the SQL query has been accepted. For example, it can be written: `Your query has been accepted` or the language of the answer changes.

As a consequence, we must send a lot of requests to find the useful data.

We will take the same example as before except that you don't get SQL query answers but only: `Your query has been accepted` or `Not Found`.

How to proceed ? 
While testing some inputs, we see that the id must be included between 1 and 5. We inject: 
> `40' OR ascii(substring(password,1,1))>25 --  `

REM:
+ `ascii()` translate a character to his ascii code.
+ `substring` return a part of a string (`substring(string,start,size)`).

So if the query is accepted, we know, in our example, that there is a password which start by a character whose ascii code is greater than 25. As such we can find all the password using dichotomy.

NB:
+ An ascii code is always positive. So we can use it to find the names of tables and fields. Still in the same example, we can think that there is a field called user. We inject `40' OR ascii(substring(user,1,1))>0 -- `. If this is accepted, we know that there is a field starting with a “u”. Let’s try for “s” and so on.
+ We also have access to tables differing from the default one. For example if the form looks in the Id table but that the useful information is in Users then we can inject: `1' AND ASCII(SUBSTRING((SELECT password FROM users OFFSET 0 LIMIT 1) , 1 , 1))>25 -- `.

## 3- Blind injections:

# II- System calls: