Table of Contents:
* Intro
  * [Overview and Goals](#overview-and-goals)
* Technical Content
  * [Mysqld configuration on Kali](#mysqld-configuration-on-kali)
  * [Deliverables](#deliverables)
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
* 1.  Display the Login name and password for arbitrary user
  * `127.0.0.1:8090/Less-1/?id=7`
  * `SELECT * FROM users WHERE id='7' LIMIT 0,1`
  * <img width="779" height="337" alt="{288B684B-AE79-49BA-AA09-4927FCA04A0D}" src="https://github.com/user-attachments/assets/25ff9c1d-cea2-4e40-abba-132ab03f130b" />
    * This shows me that the structure of my SQL injection is in the table called users in a column "id". I found an arbitrary user in this column with the username column "batman" and password column "mob!le".
* 2.  Error condition when number of columns are exceeded
  * `127.0.0.1:8090/Less-1/?id=7`
  * <img width="777" height="187" alt="{9AFC37E5-EB42-4577-AE02-B0E3C4604857}" src="https://github.com/user-attachments/assets/f3dac230-ed8c-46e8-8aa1-64a022fdf08b" />
* 3.  A Union select that displays your own value for login name and password
  * <img width="776" height="296" alt="{85FAE409-28AF-4CF5-B446-423FF3597EFA}" src="https://github.com/user-attachments/assets/4dcd5287-a7b2-4f74-9998-8ce85f2a011a" />
* 4.  Another union that displays the mysql user and database
* 5.  A union that dumps all the tables in the current database
* 6.  A union that dumps all the usernames and passwords
* 7.  Figure out how to run sqlmap against the vulnerable uri:  http://127.0.0.1:8090/Less-1?id=1
  * Run this using Medium Difficulty and Intermediate Enumeration.
  * Figure out how to dump the contents of the users table in the security database.
  * Provide a screenshot showing the results of dumping the user's table.