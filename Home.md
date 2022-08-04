this repository is for restaurant website using php and sql. for keeping the records of the website we connect it with the database that has been created. this database has 5 tables: tbl_admin: this table has 4 columns: id, full_name, username and password tbl_food: this table has 5 columns: id , title, price, image_name, category tbl_order: this table has 11 columns: id, food, price, qty, total, order_date, status, customer_name, customer_contact, customer_email, customer_address tbl_table: this table has 6 columns:id, customer_name, customer_contact, customer_email, date, num_people tbl_user: this table has 7 columns: id, first_name, last_name, email, phone, address, password

the website includes: 1- home page that has a search bar that able's the user to search for desired food this search bar is connected with database to get the food that are available.


2- menu page that has foods for order if user likes a food to order their is a order now button with selection of it user get access to the page that user should declare the quantity of food and information about his self and select confirm order button to place order. information of order will be stored in the database.


3-reservation page that has a form for reserve table this form needs user name, number, email, date of reservation and for how many persons that should be reserved.

4- contact page has that contact number, email, and address of the restaurant.

5-if the user is new the user needs to signup if the user has account then the user should login.

this website include admin page that control website. this page has dashboard that include number of users, orders, canceled order, foods, revenue generated and more. we get access to this information through database.


admin page can add, update, delete food from menu

admin page has ability to see orders

admin page can see reservation details

admin page can manage users

admin page can manage admins
