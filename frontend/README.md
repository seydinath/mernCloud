# MERN Todo List - Frontend

A modern, responsive React application for managing tasks. Built with React 19 and Vite, this frontend communicates with a Node.js/Express backend API to create, retrieve, and delete todos stored in MongoDB.

## Overview

This is the frontend component of the MERN (MongoDB, Express, React, Node.js) Todo List application. It provides a user-friendly interface for managing daily tasks with real-time synchronization with the backend API.

## Features

- View all tasks in real-time
- Add new tasks with form validation
- Delete completed or unwanted tasks
- Responsive design for desktop and mobile devices
- Fast development experience with Vite
- Code quality with ESLint
- React 19 with modern hooks (useState, useEffect)

## Technology Stack

- **React** 19.1.1 - UI library
- **Vite** 7.1.7 - Build tool and dev server
- **Axios** 1.13.0 - HTTP client for API requests
- **React DOM** 19.1.1 - DOM rendering library
- **ESLint** 9.36.0 - Code linting and formatting
- **Babel React Compiler** - Automatic code optimization

## Prerequisites

- Node.js >= 18
- npm or yarn package manager
- Backend server running on http://localhost:5000 (or configured URL)

## Installation

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

## Running the Application

### Development Mode

Start the development server with hot module replacement:
```bash
npm run dev
```

The application will be available at `http://localhost:5173` by default.

### Production Build

Create an optimized production build:
```bash
npm run build
```

The build artifacts are generated in the `dist` folder.

### Preview Production Build

Preview the production build locally:
```bash
npm run preview
```

## Code Quality

### Linting

Check code for style and quality issues:
```bash
npm run lint
```

## Project Structure

```
frontend/
├── src/
│   ├── App.jsx           - Main application component
│   ├── App.css           - Application styles
│   ├── main.jsx          - Entry point
│   ├── index.css         - Global styles
│   └── assets/           - Static assets (images, icons, etc.)
├── public/               - Public static files
├── index.html            - HTML entry point
├── package.json          - Dependencies and scripts
├── vite.config.js        - Vite configuration
└── eslint.config.js      - ESLint rules
```

## API Integration

The frontend communicates with the backend API at the following endpoints:

- `GET /api/todos` - Fetch all tasks
- `POST /api/todos` - Create a new task
- `DELETE /api/todos/:id` - Delete a task by ID

## Environment Configuration

Create a `.env` file in the frontend directory if you need to configure the API base URL:

```env
VITE_API_URL=http://localhost:5000
```

## Performance Optimization

- React Compiler is enabled for automatic optimization
- Vite provides fast Hot Module Replacement (HMR)
- Production builds are minified and tree-shaken
- Code splitting for optimal bundle size

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Troubleshooting

### Port 5173 already in use

Specify a different port:
```bash
npm run dev -- --port 3000
```

### Cannot connect to backend API

Ensure the backend server is running and accessible. Check the API URL in your axios requests matches the backend URL.

### Module not found errors

Run `npm install` again and clear node_modules:
```bash
rm -r node_modules
npm install
```

## Contributing

Contributions are welcome. Please ensure code passes linting before submitting changes:
```bash
npm run lint
```


