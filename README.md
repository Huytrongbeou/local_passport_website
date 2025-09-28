# Local Passport Website

A complete web application with user authentication using Passport.js and EJS templates.

## What's Inside
- User registration and login web pages
- Password hashing with bcrypt
- Session-based authentication with Passport.js
- EJS templates for frontend
- MongoDB integration

## Setup
1. Install packages: `npm install`
2. Make sure MongoDB is running on port 27017
3. Start server: `node app.js`
4. Visit: http://localhost:3000

## Web Pages

### Registration Page  
- **URL:** http://localhost:3000/register
- User registration form
  <img width="1920" height="1077" alt="image" src="https://github.com/user-attachments/assets/b78aa344-b514-4236-a90a-29c1c76f5cd6" />
- Register success and check user in database
    <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/84ce755e-cbfc-4bfe-9d48-8f9e4522ba61" />
- Redirects to login after successful registration
  
### Home/Login Page
- **URL:** http://localhost:3000/login
- Simple login form
  <img width="1909" height="1080" alt="image" src="https://github.com/user-attachments/assets/4d02b0b9-f1e5-42b5-bfbf-371fee3fb121" />
- Login success and check with cookie 
  <img width="1916" height="1071" alt="image" src="https://github.com/user-attachments/assets/79e4628f-d9f8-4af7-90f2-2d4eeb589ea8" />
- Link to registration page


### Profile Page (Protected)
- **URL:** http://localhost:3000/profile
- Shows welcome message with username
- Only accessible after login
- Has logout link
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/434b6502-5770-4e7f-ae9d-77c7748cccf2" />

## How to Use
1. **Register** - Go to `/register` and create an account
2. **Login** - Use your credentials to log in
3. **Profile** - After login, you'll see your profile page
4. **Logout** - Click logout to end session

## How It Works
- **EJS Templates** render HTML pages
- **Passport.js** handles authentication
- **Sessions** remember logged-in users
- **Protected routes** redirect to login if not authenticated
- **Form submissions** use POST requests

## File Structure
```
views/
├── login.ejs      # Login form
├── register.ejs   # Registration form
└── profile.ejs    # User profile page

routes/
└── auth.js        # All authentication routes

config/
└── passport.js    # Passport configuration

models/
└── User.js        # User database model
```

## Database
- Database: `passportAuth`
- Collection: `users`

## Features
- ✅ User registration with validation
- ✅ Secure login with password hashing
- ✅ Session management
- ✅ Protected routes
- ✅ Simple and clean UI
- ✅ Automatic redirects after login/logout
