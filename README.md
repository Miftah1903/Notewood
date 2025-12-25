NoteWood 🌳

A collaborative note-sharing platform designed exclusively for students of the School of Science and Engineering & Technology (SOSET) at East Delta University (EDU). NoteWood creates a connected digital space where students can efficiently share knowledge, upload academic notes, and support each other's academic growth.

🌟 Overview

NoteWood is a web-based platform that transforms how SOSET students access and share academic resources. With a clean, user-friendly design, it promotes collaboration and learning by enabling students to upload, share, and access academic notes easily in one centralized location. Students can log in using their university credentials, upload their own notes, and explore resources shared by their peers.

🚀 Features

Core Functionality

🔐 Secure Authentication: Firebase-powered login system using university student IDs.

📝 Note Management: Full CRUD operations (Create, Read, Update, Delete) for notes.

📁 File Attachments: Support for PDFs, Images, and Documents with Cloudinary storage.

🔍 Smart Search: Quick keyword-based search functionality.

🏷️ Smart Categorization: Organize notes by categories (Lecture, Assignment, Lab Report, Project, Research, Personal).

📱 Responsive Design: Fully responsive interface built with React and Tailwind CSS.

☁️ Cloud Storage: Secure file uploads and persistent data storage.

User Experience

Clean & Minimal Interface: Distraction-free note-taking environment.

Smooth Animations: Framer Motion integration for enhanced user experience.

Persistent Data: MongoDB Atlas integration for reliable database management.

Cross-platform Access: Available on desktop, tablet, and mobile devices.

🛠️ Tech Stack

Frontend

React.js - Modern UI library

Tailwind CSS - Utility-first CSS framework

Framer Motion - Animation library

Lucide React - Beautiful icons

React Hook Form - Form validation and handling

React Hot Toast - Notifications

SweetAlert2 - Beautiful alerts and confirmations

Backend & Infrastructure

Node.js - Runtime environment

Express.js - Web framework

MongoDB Atlas - Cloud database

Cloudinary - File storage service

Firebase Auth - Authentication service

Vite - Build tool and development server

📋 Page Structure

1. Home Page 🏠

Purpose: Welcome users and introduce the platform's mission.

Key Elements: Engaging headline, introductory text, and clear call-to-action buttons.

2. Login Page 🔐

Purpose: Secure access for SOSET students.

Key Elements: ID/Password fields, Google Sign-in, and account recovery options.

3. Notes Dashboard 📊

Purpose: Personal workspace for note management.

Key Elements: Upload forms, filtering options, search bar, and personal note list.

4. Profile Page 👤

Purpose: Manage personal information and uploaded content.

Key Elements: User details (Name, ID, Email) and management of personal uploads.

💻 Installation & Setup

Prerequisites

Node.js (LTS version)

Git

MongoDB Atlas account

Cloudinary account

Firebase project

Backend Setup

# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create environment variables (.env)
# Add your credentials:
# PORT=5000
# DB_USER=your_mongodb_username
# DB_PASS=your_mongodb_password
# CLOUDINARY_CLOUD_NAME=your_cloud_name
# CLOUDINARY_API_KEY=your_api_key
# CLOUDINARY_API_SECRET=your_api_secret

# Start the server
npm start


Frontend Setup

# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Run development server
npm run dev


🌐 Deployment with Ngrok (Local Backend to Deployed Frontend)

If your frontend is deployed but backend runs locally:

Download Ngrok from ngrok.com.

Expose your local server: ngrok http 5000.

Copy the https URL provided by Ngrok.

Update BASE_URL in your frontend code (e.g., AddNote.jsx) with this URL.

📂 Project Structure

Notewood/
├── backend/
│   ├── index.js          # Main Express server & API routes
│   ├── .env              # Environment variables
│   └── package.json
└── frontend/
    ├── src/
    │   ├── pages/        # Home, Login, Dashboard, Profile
    │   ├── components/   # Navbar, Footer, NoteCard
    │   ├── context/      # AuthContext
    │   └── assets/       # Styles and Images
    └── package.json


🔗 API Endpoints

Method

Endpoint

Description

GET

/notes

Fetch all notes (supports ?email= query)

GET

/notes/user/:email

Fetch notes for specific user

POST

/notes

Create new note with file attachment

PUT

/notes/:id

Update existing note

DELETE

/notes/:id

Delete a note

🌟 Key Benefits

Enhanced Collaboration: Students can easily share and access study materials.

Organized Learning: Smart categorization helps maintain academic organization.

Time Efficiency: Quick search and filtering saves study time.

Secure Platform: University-specific authentication ensures community safety.

🤝 Contributing

We welcome contributions from SOSET students and developers! Please feel free to submit pull requests or open issues for bugs and feature requests.

🏫 Institution

East Delta University (EDU) School of Science and Engineering & Technology (SOSET)

Team: The Neophytes

NoteWood - Where Knowledge Grows Together 🌱

"Knowledge increases by sharing, not by saving." - NoteWood Philosophy
