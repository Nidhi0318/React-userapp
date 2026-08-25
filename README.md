# React + Node.js User Registration API

## 📌 Project Overview

This project demonstrates how to connect a **React frontend** with a **Node.js + Express backend** using a REST API.

The application provides a simple form where users can enter:

* Name
* Email
* Age

When the form is submitted, React sends the data to the Express backend using a `POST` request. The backend validates the data, creates a user object, and returns a JSON response.

## 🛠️ Technologies Used

* **React.js** – Frontend
* **Node.js** – Backend runtime
* **Express.js** – REST API
* **CORS** – Allows communication between frontend and backend
* **JavaScript**
* **Fetch API** – Sends requests from React to Express

## 📂 Project Structure

```text
project-folder/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── node_modules/
│
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   └── main.jsx
    ├── package.json
    └── node_modules/
```

## 🚀 Backend Setup

Open a terminal inside the backend folder.

### 1. Initialize Node.js

```bash
npm init -y
```

### 2. Install dependencies

```bash
npm install express cors
```

### 3. Start the server

```bash
node server.js
```

The backend will run at:

```text
http://localhost:5000
```

Expected terminal output:

```text
Server running at http://localhost:5000
```

## ⚛️ Frontend Setup

Open another terminal inside the frontend folder.

Install the required packages:

```bash
npm install
```

Start the React development server:

```bash
npm run dev
```

Open the URL shown in the terminal, usually:

```text
http://localhost:5173
```

## 🔗 API Endpoint

### Create User

**POST**

```text
http://localhost:5000/api/users
```

### Request Body

```json
{
  "name": "Nidhi",
  "email": "nidhi@example.com",
  "age": 23
}
```

### Successful Response

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": 1724567890123,
    "name": "Nidhi",
    "email": "nidhi@example.com",
    "age": 23
  }
}
```

## ❌ Validation

The backend checks whether `name`, `email`, and `age` are provided.

If any field is missing, the API returns:

```json
{
  "success": false,
  "message": "Name, email and age are required"
}
```

with HTTP status:

```text
400 Bad Request
```

## 🔄 Application Flow

```text
User enters details
        ↓
React Form
        ↓
handleSubmit()
        ↓
Fetch API
        ↓
POST /api/users
        ↓
Express Backend
        ↓
Validate input
        ↓
Create User Object
        ↓
Return JSON Response
        ↓
React displays message
```

## 🧪 Testing

1. Start the backend using `node server.js`.
2. Start the React frontend using `npm run dev`.
3. Open the React application in your browser.
4. Enter a name, email, and age.
5. Click **Add User**.
6. The message **"User created successfully"** will be displayed.
7. The created user will also appear in the backend terminal.

## 📌 Important Notes

* The application currently stores users only temporarily in memory.
* Restarting the Node.js server removes previously created users.
* No database is connected in this version.
* CORS is enabled so the React frontend can communicate with the Express backend.
* The frontend runs on a different port from the backend.

## 🎯 Learning Objectives

This project helps demonstrate:

* Creating an Express server
* Creating REST API endpoints
* Handling `POST` requests
* Using `express.json()`
* Enabling CORS
* Sending JSON from React to a backend
* Using the Fetch API
* Handling API responses and errors
* Connecting a React frontend with a Node.js backend

## 👩‍💻 Author

**Nidhi M**
