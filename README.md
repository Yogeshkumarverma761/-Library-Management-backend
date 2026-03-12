# Library Management System - Backend

A university Library Management System Backend built with Node.js, Express, and MongoDB.

## Features
- Add new books
- View all book records
- Get book by ID
- Update book details
- Delete book records
- Search books by title or author
- Global error handling
- MongoDB integration with Mongoose

## Tech Stack
- **Node.js**
- **Express.js**
- **MongoDB & Mongoose**
- **Dotenv** (Environment Variables)
- **CORS** (Cross-Origin Resource Sharing)

## Prerequisites
- Node.js installed
- MongoDB URI (Local or Atlas)

## Project Setup
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd library-management-system-backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the root directory and add the following:
   ```env
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   NODE_ENV=development
   ```
4. Start the server:
   ```bash
   # For development
   npm run dev

   # For production
   npm start
   ```

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/books` | Add a new book |
| GET | `/books` | Get all book records |
| GET | `/books/:id` | Get book by ID |
| PUT | `/books/:id` | Update book details |
| DELETE | `/books/:id` | Delete book record |
| GET | `/books/search?title=...&author=...` | Search books |

## Deployment on GitHub
1. Initialize git:
   ```bash
   git init
   ```
2. Create `.gitignore`:
   ```text
   node_modules
   .env
   ```
3. Commit and push:
   ```bash
   git add .
   git commit -m "Initial commit"
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```

## Deployment on Render
1. Create a new **Web Service** on Render.
2. Connect your GitHub repository.
3. Configure the following:
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
4. Add Environment Variables in Render:
   - `MONGO_URI`: (Your MongoDB Atlas URI)
   - `NODE_ENV`: `production`
   - `PORT`: `10000` (or leave default)

## Author
Yogesh Kumar Verma.
