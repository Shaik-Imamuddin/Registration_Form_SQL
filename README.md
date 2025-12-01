# Registration_Form_SQL
Registration Form using React, Node, Express and SQL

Installation Requirements:

frontend:
npx create-react-app frontend

replace the src file

backend:
npm init -y
npm install express mysql2 cors

replace the sql password

Schema:

database:
create database studentregdb;

table:
create table users(
    id int auto_increment primary key,
    username varchar(100) not null,
    email varchar(100) not null unique,
    phone varchar(15) not null,
    password varchar(255) not null
);