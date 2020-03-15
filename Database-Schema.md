# Database Schema

users
column name	data type	details
id	integer	not null, primary key
email	string	not null, indexed, unique
password_digest	string	not null
zipcode	string	not null
firstname	string	not null
lastname	string	not null
birthday	string	
session_token	string	not null, indexed, unique
created_at	datetime	not null
updated_at	datetime	not null
index on email, unique: true
index on session_token, unique: true
