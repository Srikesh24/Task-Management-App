Task Management App

A professional Task Management App built with Angular, Node.js, Express, and JSON Server. The application helps users create, organize, track, and manage tasks using a visual drag-and-drop workflow.

Overview

Task Management App provides a simple workspace for managing tasks across customizable workflow columns.

Users can:

Register and log in

Sign in with Google

Create, edit, and delete tasks

Move tasks between workflow columns using drag and drop

Reorder tasks within a column

Create, rename, and delete columns

Set task priorities and due dates

Search tasks

Sort tasks by priority or date

Upload task attachments

View overdue, due-soon, and on-track task status

View project analytics and charts

View recent activity

Update their password

Reset a forgotten password using an email OTP

Switch between light and dark themes

Log out securely from the current session

Technology Stack

Frontend

Angular 19

TypeScript

HTML5

CSS3

Angular CDK Drag & Drop

Chart.js

SweetAlert2

Animate.css

Canvas Confetti

RxJS

Backend

Node.js

Express.js

Nodemailer

CORS

Body Parser

Gmail SMTP for OTP email delivery

Data/API

The project currently uses JSON Server for user, task, and column data.

Default API:

http://localhost:3000

Backend OTP server:

http://localhost:5000

Project Structure

Task Management App/
│
├── backend/
│   ├── server.js
│   └── package.json
│
├── src/
│   ├── app/
│   │   ├── board/
│   │   │   ├── board.component.html
│   │   │   ├── board.component.css
│   │   │   ├── board.component.ts
│   │   │   └── board.component.spec.ts
│   │   │
│   │   ├── login/
│   │   ├── register/
│   │   └── services/
│   │       ├── auth.service.ts
│   │       ├── task.service.ts
│   │       └── column.service.ts
│   │
│   ├── app.component.html
│   ├── app.component.ts
│   ├── app.config.ts
│   ├── index.html
│   └── styles.css
│
├── angular.json
├── package.json
└── README.md

Main Modules

1. Authentication

The authentication module supports:

User registration

Email/password login

Google Sign-In

Logout

Password update

Forgot-password OTP verification

2. Task Board

The main board contains workflow columns such as:

NEW TASK → IN PROGRESS → COMPLETED → DELIVERED

Tasks can be dragged between columns.

3. Task Management

Each task can contain:

Title

Description

Priority

Due date

Attachment

Status

User ownership

4. Column Management

Users can:

Add new columns

Rename columns

Delete columns

Reorder columns

5. Analytics

The project dashboard provides:

Total tasks

Completed tasks

Overdue tasks

Completion percentage

Sprint progress

Burndown chart

Weekly productivity

Tasks by column

Tasks by priority

Due-date status

Column progress

6. Activity Feed

The application records useful task activity such as:

Task created

Task updated

Task deleted

Task moved between columns

Installation

Prerequisites

Install:

Node.js

npm

Angular CLI

Check the installations:

node --version
npm --version
ng version

Frontend Setup

Open a terminal in the main project directory:

npm install

Start Angular:

npm start

or:

ng serve

Open:

http://localhost:4200

Backend Setup

Open another terminal:

cd backend
npm install

Start the OTP server:

node server.js

The server runs on:

http://localhost:5000

JSON Server Setup

The Angular application expects JSON Server to provide the user/task/column API on port 3000.

If your project contains db.json, start JSON Server with:

npx json-server --watch db.json --port 3000

The application then uses endpoints such as:

GET    /users
POST   /users
PATCH  /users/:id

GET    /tasks
POST   /tasks
PATCH  /tasks/:id
DELETE  /tasks/:id

GET    /columns
POST   /columns
PATCH  /columns/:id
DELETE /columns/:id

OTP Email Configuration

The Forgot Password feature sends a six-digit OTP through Gmail.

Recommended setup

Use a Google App Password, not your normal Gmail password.

Set the credentials as environment variables in PowerShell:

$env:EMAIL_USER="your-gmail@gmail.com"
$env:EMAIL_PASS="YOUR_16_CHARACTER_APP_PASSWORD"

Then start:

node server.js

Important security rule

Never commit a real Gmail password or App Password to GitHub.

For production, move all email credentials into environment variables or a secure secrets manager.

Forgot Password Flow

User selects Forgot Password
          ↓
Enters registered email
          ↓
Angular sends request to /send-otp
          ↓
Node.js + Nodemailer generates and sends OTP
          ↓
User enters OTP
          ↓
Angular sends OTP to /verify-otp
          ↓
OTP verified
          ↓
User enters new password
          ↓
Password is updated

Application Workflow

Login / Register
       ↓
Task Management App
       ↓
Search / Filter / Sort
       ↓
Create or Edit Task
       ↓
Drag & Drop Workflow
       ↓
Track Due Dates & Priorities
       ↓
Analytics Dashboard
       ↓
Activity Feed

Theme & Branding

The application has been redesigned and branded as:

Task Tracker / Task Management App

The interface uses a professional task-management style with:

Modern cards

Workflow columns

Responsive layouts

Professional blue/slate visual language

Light and dark modes

Interactive status indicators

Analytics dashboard

Build for Production

Run:

npm run build

The production build will be generated in:

dist/

Testing

Run Angular unit tests:

npm test

or:

ng test

Common Problems

MODULE_NOT_FOUND when starting backend

Run:

cd backend
npm install
node server.js

OTP email is not being sent

Check:

2-Step Verification is enabled on the Gmail account.

A Google App Password was created.

EMAIL_USER contains the intended sender email.

EMAIL_PASS contains the App Password.

Backend is running on port 5000.

Application cannot load users/tasks

Make sure JSON Server is running on:

http://localhost:3000

Angular page does not update

Try:

npm install
npm start

and refresh the browser.

Security Notes

This project is intended primarily for learning, academic, and demonstration purposes.

For a production deployment, improve:

Password hashing with bcrypt/Argon2

JWT/session-based authentication

OTP expiration and one-time use

Rate limiting

Input validation

HTTPS

Secure HTTP-only cookies

Environment-based secrets

Database-level authorization

File-upload validation

Server-side authorization for every task/user request

Future Enhancements

Potential improvements include:

Real-time collaboration

Team workspaces

Task comments

@mentions

Notifications

Recurring tasks

Calendar integration

AI task prioritization

AI-generated task summaries

Smart deadline prediction

Email and push notifications

Role-based access control

PostgreSQL/MongoDB integration

Cloud deployment

PWA/mobile application

Author

Srikesh Thatipalli

Project: Task Management App

License

This project is intended for educational and project demonstration purposes.