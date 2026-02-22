# clims

Database for the projects:

Database demo

<!-- Nail Techs Table -->

CREATE TABLE nail_techs (
id INT PRIMARY KEY AUTO_INCREMENT,
f_name VARCHAR (50) NOT NULL,  
 s_name VARCHAR (50) NOT NULL,
commission_rate DECIMAL (4, 2) NOT NULL,
phone VARCHAR (15)
);

<!-- Clients Table -->

CREATE TABLE clients (
id INT PRIMARY KEY AUTO_INCREMENT,
f_name VARCHAR (50) NOT NULL,
s_name VARCHAR (50) NOT NULL,
phone VARCHAR (15) NOT NULL,
created_at TIMESTAMP DEFAULT current_timestamp,
UNIQUE (phone)
);
