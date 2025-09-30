# CRUD Assessment API (Node.js + Express + MongoDB + JWT)

A simple CRUD API for managing users with authentication and authorization.

## Extra Feature Added
- Added a **login route** and protected the **update** and **delete** routes using JWT token.
- Only authenticated users can update or delete their own account.

## Features
- Register User
- Login User (JWT token)
- Get All Users
- Get User by ID
- Update User (only self, protected)
- Delete User (only self, protected)
- Centralized error handling
- JWT Authentication Middleware

## Tech Stack
- Node.js
- Express.js
- MongoDB + Mongoose
- JWT Authentication
- Bcrypt.js for password hashing

## Setup Instructions
1. Clone repo & install dependencies:
   ```bash
   git clone https://github.com/dheeraj9918/crud-assesment.git
   cd crud-assesment
   npm install
