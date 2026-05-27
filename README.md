# Express Backend & React Frontend Project

This project demonstrates fetching data from an Express backend and displaying it in a React component.

## Project Structure

```
├── backend/
│   ├── server.js           # Express server with API endpoints
│   ├── package.json        # Backend dependencies
│   └── .gitignore
├── frontend/
│   ├── public/
│   │   └── index.html      # HTML entry point
│   ├── src/
│   │   ├── App.js          # Main React component
│   │   ├── App.css         # Styles
│   │   └── index.js        # React DOM render
│   ├── package.json        # Frontend dependencies
│   └── .gitignore
└── README.md
```

## Backend API

The Express backend provides:
- **GET /api/users** - Returns list of all users
- **GET /api/users/:id** - Returns a specific user by ID
- **GET /api/health** - Health check endpoint

Mock data includes 3 sample users with id, name, and email.

## Getting Started

### Installation

1. **Install Backend Dependencies:**
   ```bash
   cd backend
   npm install
   ```

2. **Install Frontend Dependencies:**
   ```bash
   cd frontend
   npm install
   ```

### Running the Application

In separate terminal windows:

1. **Start Backend:**
   ```bash
   cd backend
   npm start
   ```
   Backend will run on http://localhost:5000

2. **Start Frontend:**
   ```bash
   cd frontend
   npm start
   ```
   Frontend will run on http://localhost:3000 and automatically open in your browser

## How It Works

1. The React component in `App.js` uses `useEffect` to fetch data from the backend when the component mounts
2. The `fetch` call connects to `http://localhost:5000/api/users`
3. The data is stored in state and displayed as cards
4. A refresh button allows users to manually refetch the data
5. Loading and error states are displayed appropriately

## Features

- ✅ Fetch data from Express backend
- ✅ Display data in a responsive grid layout
- ✅ Loading state while fetching
- ✅ Error handling
- ✅ Manual refresh button
- ✅ CORS enabled for local development
