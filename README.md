# Flask Login Demo

This is a simple Flask app with a login page. User credentials are read from a MySQL database (`demo`), table `user` (columns: id, user_name, password). Passwords are stored hashed.

## Setup

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
2. Configure MySQL connection in `app.py` (update user/password if needed).
3. Ensure your MySQL database `demo` and table `user` exist:
   ```sql
   CREATE DATABASE demo;
   USE demo;
   CREATE TABLE users (
     id INT PRIMARY KEY AUTO_INCREMENT,
     user_name VARCHAR(255) NOT NULL,
     password VARCHAR(255) NOT NULL
   );
   ```
4. Add users with hashed passwords. Example to hash a password in Python:
   ```python
   from werkzeug.security import generate_password_hash
   print(generate_password_hash('yourpassword'))
   ```
   Then insert into MySQL:
   ```sql
   INSERT INTO user (user_name, password) VALUES ('yourusername', 'hashedpassword');
   ```

## Run

```
python app.py
```

Visit http://127.0.0.1:5000/login
