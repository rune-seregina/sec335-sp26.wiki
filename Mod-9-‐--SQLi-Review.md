Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [Mysqld configuration on Kali](#mysqld-configuration-on-kali)
  * [Deliverables](#deliverables)
    * [1. Display the Login Name and Password For Arbitrary User](#1--display-the-login-name-and-password-for-arbitrary-user)
    * [2. Error Condition When Number of Columns are Exceeded](#2--error-condition-when-number-of-columns-are-exceeded)
    * [3. A Union Select That Displays Your Own Value for Login Name and Password](https://github.com/rune-seregina/sec335-sp26/wiki/Mod-9-%E2%80%90--SQLi-Review/_edit#3--a-union-select-that-displays-your-own-value-for-login-name-and-password)
    * [4. Another Union That Displays the MySQL User and Database](#4--another-union-that-displays-the-mysql-user-and-database)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Overview and Goals
While I have practiced a little bit of SQL injection in SEC260, but I need to get some real practice.
***
#### Resources
* https://www.w3schools.com/sql/sql_injection.asp
* https://portswigger.net/web-security/sql-injection/union-attacks
***
#### Mysqld configuration on Kali
* Luckily, mysqld was already installed
  * `sudo systemctl enable mysqld`
  * `sudo systemctl start mysqld`
  * `sudo mysql_secure_installation`
    * change root password, remove anon users, disallow root login remotely, remove test database, reload privilege tables
  * `mkdir -p ~/sec335/week9`
  * `cd ~/sec335/week9`
  * `git clone https://github.com/skyblueee/sqli-labs-php7.git`
  * `cd sqli-labs-php-7`
  * `nano sql-connections/db-creds.inc`
    * <img width="975" height="225" alt="image" src="https://github.com/user-attachments/assets/991999f8-6580-48d5-8f0a-05f3be8b6ba0" />
  * `cd /home/champuser/sec335/week9/sqli-labs-php7`
  * `php -S 127.0.0.1:8090 -t .`
* Error handling
  * <img width="975" height="748" alt="image" src="https://github.com/user-attachments/assets/f22064f3-ff10-4ff8-99e9-11da70730798" />
***
#### Deliverables
* #### 1.  Display the Login name and password for arbitrary user
  * `127.0.0.1:8090/Less-1/?id=7`
  * `SELECT * FROM users WHERE id='7' LIMIT 0,1`
  * <img width="779" height="337" alt="{288B684B-AE79-49BA-AA09-4927FCA04A0D}" src="https://github.com/user-attachments/assets/25ff9c1d-cea2-4e40-abba-132ab03f130b" />
    * This shows me that the structure of my SQL injection is in the table called users in a column "id". I found an arbitrary user in this column with the username column "batman" and password column "mob!le".
* #### 2.  Error condition when number of columns are exceeded
  * `127.0.0.1:8090/Less-1/?id=-1' union all select 1,4--+`
  * <img width="777" height="187" alt="{9AFC37E5-EB42-4577-AE02-B0E3C4604857}" src="https://github.com/user-attachments/assets/f3dac230-ed8c-46e8-8aa1-64a022fdf08b" />
    * I tested how many columns were in the table by selecting 1,2 , 1,3 , 1,4... until it gave me an error.
    * I did this using a UNION statement. A UNION statement combines multiple SQL queries into one. I utilize union statements a lot in this exercise because the website requires an input for ID, but I can further gain information to the server by giving it a nothing value (-1 in this case, which won't return anything) and then tacking on an extra command.
    * In this case the extra command was to select columns 1-4, when only columns 1-3 are valid. 
    * I always end my queries with `--+` which is for commenting out the rest of the SQL query.
* #### 3.  A Union select that displays your own value for login name and password
  * `127.0.0.1:8090/Less-1/?id=-1' union all select 1,"rune,"something"--+`
  * `SELECT * FROM users WHERE id='-1' union all select 1,"rune","something"--' LIMIT 0,1`
  * <img width="776" height="296" alt="{85FAE409-28AF-4CF5-B446-423FF3597EFA}" src="https://github.com/user-attachments/assets/4dcd5287-a7b2-4f74-9998-8ce85f2a011a" />
    * Similarly to above, I can use a union statement and change the attached SELECT statement to display my own values.
    * For the second column, instead of giving a number value, I give the string "rune" for username.
    * For the third column, instead of giving a number value, I give the string "something" for password.
* #### 4.  Another union that displays the mysql user and database
  * <img width="957" height="274" alt="image" src="https://github.com/user-attachments/assets/061f45f1-7e0b-4e94-aac7-5934af3c64a5" />

* 5.  A union that dumps all the tables in the current database
* 6.  A union that dumps all the usernames and passwords
* 7.  Figure out how to run sqlmap against the vulnerable uri:  http://127.0.0.1:8090/Less-1?id=1
  * Run this using Medium Difficulty and Intermediate Enumeration.
  * Figure out how to dump the contents of the users table in the security database.
  * Provide a screenshot showing the results of dumping the user's table.