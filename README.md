ATM Management System

Overview
This project is a web-based Automated Teller Machine (ATM) simulator. This application offers a web-based platform for conducting financial operations. It consists of the back-end application, a database that stores information about the accounts, and a user interface. The user interface is created using HTML programming language, Cascading Style Sheet (CSS), and JavaScript.
Features
The application has several features for the users, which include:
• User authentication by using the PIN code (pin.html).
• Money deposit (deposit.html).
• Cash withdrawal (withdraw.html).
• Money transfer (transfer.html).
• Account balance (balance.html).
• Mini-statement (mini _statement.html).
• Fast-cash withdrawal (fast_cash.html).
• PIN change (change_pin.html).
• User-friendly interface with language selection options (language.html).
• Receipt print option (receipt.html).
• Admin dashboard admin_dashboard.html and a separate admin login page (admin_login.html).

Backend
The application’s backend uses the python programming language and is created using Python version 3.14. Some of the files that support the proper functioning of the backend are listed below:
• app.py – file with the Python code that runs the application.
Frontend
The application’s Frontend uses HTML, CSS, and JavaScript and is stored in files listed below:
• The HTML files are stored in the templates folder and include the instruction file base.html from which all other HTML files are inherited.
• The CSS files are stored in the static/css folder. The style.css file contains the style information for the HTML files.
• The JavaScript files are stored in the static/js folder. The script.js file contains scripts that add interactivity to the web application.

DataBase
The application uses the Structured Query Language (SQL) to design and manage the database. The files that contain the code needed to create and maintain the database are listed below:
• atm_database.sql – file with the SQL code that creates database objects.
• db_config.py – file with the database connection information.
• DBMS_Report.md – database documentation file.

Other files
The other files that are needed to run the application are listed below:
• Requirements.txt – file with information about the packages used to run the application.
• Clone the repository into the local directory of the computer.
• Install the packages listed in the requirements.txt file.
• Create a database and run the file atm_database.sql in the database to create the database objects.
• Launch the app.py file to run the application.
