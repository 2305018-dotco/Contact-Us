
1.	Create repository Contact-Us
2.	VM Command:
a.	sudo apt install apache2 php libapache2-mod-php mysql-server php-mysql -y

b.	sudo mysql -u root -p

c.	CREATE DATABASE web_project;

d.	SHOW DATABASES

e.	USE web_project;

f.	CREATE TABLE contacts(
Id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(50), email VARCHAR(100),
message TEXT );

g.	SHOW TABLES

h.	EXIT

i.	Cd /var/www/html

j.	Hostname -i

Gitbash:
1.	mkdir Contact-Us
2.	gd Contact-Us
3.	nano index.html
Copy paste code & Chg IP address > ctrl O , enter , ctrl X
4.	git init
5.	git add *
6.	git config --global user.email 2305018@fragnelcollege.edu.in
7.	git config --global user.name “2305018-dotco”
8.	git commit -m “Upload Success”
9.	git remote add origin https://github.com/2305018-dotco/Contact-Us.git
10.	git push origin master
11.	git remote set-url origin https://tokenURL@github.com/2305018-dotco/Contact-Us.git
12.	git push origin master
13.	git commit -m “Upload Success”
