# Threat Model Report

## 1. Project Title
Threat Model and Secure Configuration

## 2. Application Overview
This project models a small secure login web application.

Users enter their email and password through a browser.
The web server validates the credentials using stored
password hashes in the database.

## 3. Application Components

1. User
2. Web Browser
3. Web Server (Node.js and Express)
4. Database (SQLite)
5. Password Hashing (bcrypt)
6. Session Management

## 4. Important Assets

- User credentials
- Password hashes
- User account information
- Authentication sessions
- Database records
- Application availability

## 5. Security Objectives

- Protect user credentials.
- Prevent unauthorized access.
- Protect stored user information.
- Prevent session hijacking.
- Maintain application availability.
