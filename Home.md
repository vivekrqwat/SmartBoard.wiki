# SmartBoard Project Documentation

## Project Overview

SmartBoard is a collaborative digital whiteboard application that enables real-time drawing and interaction between administrators and users. The project is built using a client-server architecture with React for the frontend and Node.js with Socket.IO for the backend.

## Project Structure

The project is organized into two main directories:

- `client/`: Contains the frontend React application
- `server/`: Contains the backend Node.js server

## Backend (Server)

### `server/index.js`

The main server file that handles:

- WebSocket connections using Socket.IO
- Real-time communication between clients
- Room management for collaborative sessions
- Drawing synchronization
- Attendance tracking
- Request handling

Key features implemented:

- Socket connection management
- Room joining/leaving functionality
- Drawing data broadcasting
- Attendance system
- Request system
- Admin-specific features

## Frontend (Client)

### Core Files

1. `client/src/App.jsx`

   - Main application component
   - Handles routing and main layout

2. `client/src/Dashboard.jsx`

   - Main dashboard interface
   - Implements the digital whiteboard functionality
   - Handles real-time drawing synchronization
   - Manages user interactions and permissions
   - Features:
     - Drawing canvas
     - Admin controls
     - Attendance system
     - Request system
     - Room management

3. `client/src/socket.js`

   - Manages WebSocket connections
   - Handles real-time communication setup

4. `client/src/ThemeContex.jsx` and `Theme.jsx`
   - Theme management system
   - Provides context for application-wide theme settings
   - Handles user preferences

### Components

Located in `client/src/Component/`:

- `Dashboardcomponent/`
  - `Drawer1.jsx`: Navigation drawer component
  - `Tools.jsx`: Drawing tools and controls
- `form/`
  - `Attendance.jsx`: Attendance tracking interface
- `Request/`
  - `Request.jsx`: Request handling interface

### Pages

Located in `client/src/Pages/`

- Contains various page components for different views

## Key Features

1. **Real-time Drawing**

   - Collaborative whiteboard functionality
   - Synchronized drawing between users
   - Admin-controlled drawing permissions

2. **User Management**

   - Admin and regular user roles
   - Permission-based access control
   - User session management

3. **Attendance System**

   - Admin can send attendance requests
   - Users can mark their attendance
   - Real-time attendance tracking

4. **Request System**

   - Users can send requests to admin
   - Real-time request notifications
   - Request management interface

5. **Room Management**
   - Dynamic room creation and joining
   - Room-specific drawing sessions
   - Admin control over room access

## Technical Stack

- **Frontend:**

  - React.js
  - Material-UI (MUI)
  - Socket.IO Client
  - React Sketch Canvas
  - React Router

- **Backend:**
  - Node.js
  - Express.js
  - Socket.IO
  - HTTP Server

## Setup and Configuration

The project uses:

- Vite as the build tool (vite.config.js)
- ESLint for code linting (eslint.config.js)
- Package management through npm (package.json)

## Security Features

- Role-based access control
- Secure WebSocket connections
- Admin-specific features protection
- Session management

## Future Improvements

1. Enhanced drawing tools
2. File sharing capabilities
3. Chat functionality
4. User authentication system
5. Persistent storage for drawings
6. Multiple room support
7. Enhanced admin controls
