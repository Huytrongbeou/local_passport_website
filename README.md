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

### Home/Login Page
- **URL:** http://localhost:3000/login
- Simple login form
- Link to registration page

### Registration Page  
- **URL:** http://localhost:3000/register
- User registration form
- Redirects to login after successful registration

### Profile Page (Protected)
- **URL:** http://localhost:3000/profile
- Shows welcome message with username
- Only accessible after login
- Has logout link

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