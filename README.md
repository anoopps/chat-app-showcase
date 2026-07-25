# chat-app-showcase
# 💬 Real-Time Chat Application

A modern full-stack chat application built using React, Node.js, Express, Socket.IO, and MySQL. The application provides secure authentication, real-time messaging, chat rooms, and AI-powered smart reply suggestions.

> **Note:** This repository is intended as a project showcase. The source code is private.

---

# ✨ Features

## Authentication

- User Registration
- Secure Login
- JWT Authentication
- Protected Routes
- Persistent Login Session

---

## Chat Features

- Create Chat Rooms
- Join Chat Rooms
- Leave Chat Rooms
- Real-time Messaging
- Message Persistence
- Online User Status
- Typing Indicators
- Automatic Room Updates

---

## AI Features

- Smart Reply Suggestions
- Context-aware Response Recommendations

---

## User Experience

- Responsive Design
- Mobile Friendly
- Loading Indicators
- Error Handling
- Auto-scroll Messages
- Profile Management

---

# 📸 Screenshots

## Home Page

![Home](screenshots/homepage.jpg)

---

## Profile

![Login](screenshots/profile.jpg)

---

## Smartsuggestion 

![Register](screenshots/smart_suggestion.jpg)


---

## AI Smart Replies

![AI Replies](screenshots/smart_suggestion_update.jpg)
 
---

# 🛠 Technology Stack

## Frontend

- React
- Vite
- JavaScript
- CSS

## Backend

- Node.js
- Express.js

## Database

- MySQL
- Prisma ORM

## Authentication

- JWT
- Password Hashing

## Real-time Communication

- Socket.IO

## AI Integration

- AI-powered Smart Reply Suggestions

---

# Application Workflow

User Login
      │
      ▼
JWT Authentication
      │
      ▼
Fetch Available Chat Rooms
      │
      ▼
Join Room
      │
      ▼
Socket Connection Established
      │
      ▼
Send / Receive Messages
      │
      ▼
Store Messages in Database
      │
      ▼
Broadcast to Connected Users
      │
      ▼
Display AI Smart Reply Suggestions
 
---

# System Architecture


              React Frontend
                     │
          REST APIs + Socket.IO
                     │
          Express / Node.js Server
              │              │
              │              │
           Prisma         Socket.IO
              │              │
              └──────┬───────┘
                     │
                  MySQL
 
---

# Engineering Highlights

- JWT-based Authentication
- RESTful API Design
- Real-time Socket Communication
- Room-based Messaging
- Persistent Message Storage
- Modular Backend Architecture
- Reusable React Components
- Secure Password Storage
- API Error Handling
- Responsive User Interface
- AI-assisted User Experience
 

---

# Future Enhancements

- Group Chat
- Read Receipts
- Push Notifications
- Emoji Support
- Search Messages
- Dark Mode

---

# Project Status

✅ MVP Completed

Actively adding new features and improving the application.

---

# Disclaimer

This repository showcases the application's functionality and architecture. The implementation and source code remain private.
