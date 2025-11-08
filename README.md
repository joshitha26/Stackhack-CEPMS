# College Event Management System

A full-stack application for managing college events, programs, and feedback with role-based access control.

## Features

- **Authentication**: User registration and login with JWT tokens
- **Role-based Access**: Admin, Student, Faculty, and Trainer roles
- **Event Management**: Create, view, update, and delete events
- **Program Management**: Manage academic programs
- **Feedback System**: Students can submit feedback, faculty/admin can view
- **Event Registration**: Students can register for events
- **Trainer Assignment**: Admins can assign trainers to events

## Tech Stack

### Backend
- Node.js + Express
- MongoDB Atlas
- JWT Authentication
- Mongoose ODM

### Frontend
- React 19
- Vite
- React Router
- Axios
- Tailwind CSS

## Quick Start

### Option 1: Use Startup Scripts (Recommended)

**Windows:**
```bash
start.bat
```

**Linux/Mac:**
```bash
chmod +x start.sh
./start.sh
```

### Option 2: Manual Setup

#### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create uploads directory:
```bash
mkdir -p routes/uploads
```

4. Create a `.env` file (optional, defaults are set):
```env
MONGODB_URI=mongodb+srv://joshithareddyavutu_db_user:bhargavi@college-event12.xdips9z.mongodb.net/?appName=College-event12
JWT_SECRET=your-secret-jwt-key-change-this-in-production
PORT=5000
NODE_ENV=development
```

5. Start the backend server:
```bash
npm start
```

The server will run on `http://localhost:5000`

#### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file (optional):
```env
VITE_API_URL=http://localhost:5000/api
```

4. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:5173`

## Connection Verification

1. **Check Backend Health:**
   - Open: `http://localhost:5000/api/health`
   - Should return: `{"ok":true,"time":...}`

2. **Check Frontend Connection:**
   - Look for green connection indicator in bottom-right corner
   - Should show "✓ Backend Connected"

3. **Test Authentication:**
   - Register a new user at `/register`
   - Login at `/login`
   - Should redirect to role-specific dashboard

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)
- `GET /api/auth/users` - Get all users (admin only)

### Events
- `GET /api/events` - Get all events (public)
- `GET /api/events/:id` - Get event by ID (public)
- `GET /api/events/:id/schedule` - Get event schedule (public)
- `POST /api/events` - Create event (admin only)
- `PUT /api/events/:id` - Update event (admin only)
- `DELETE /api/events/:id` - Delete event (admin only)
- `POST /api/events/:id/register` - Register for event (student only)
- `POST /api/events/assign-trainer` - Assign trainer to event (admin only)
- `GET /api/events/trainer/my-events` - Get trainer's events (trainer only)

### Programs
- `GET /api/programs` - Get all programs (public)
- `GET /api/programs/:id` - Get program by ID (public)
- `POST /api/programs` - Create program (admin/faculty only)
- `PUT /api/programs/:id` - Update program (admin/faculty only)
- `DELETE /api/programs/:id` - Delete program (admin only)

### Feedback
- `POST /api/feedback` - Submit feedback (student only)
- `GET /api/feedback/event/:id` - Get feedback for event (faculty/admin only)
- `GET /api/feedback/summary/:id` - Get feedback summary (faculty/admin only)

### Materials
- `POST /api/materials/upload` - Upload material (trainer only)
- `GET /api/materials/:eventId` - Get materials for event (protected)

### Users
- `GET /api/users/me` - Get user profile (protected)
- `PUT /api/users/:id` - Update user (protected)
- `DELETE /api/users/:id` - Delete user (admin only)

### Health Check
- `GET /api/health` - Health check endpoint

## User Roles

- **Admin**: Full access to all features
- **Student**: Can view events, register for events, submit feedback
- **Faculty**: Can view events, programs, and feedback
- **Trainer**: Can view assigned events and upload materials

## Testing the Application

1. **Start both servers** (backend and frontend)

2. **Register a new user**:
   - Go to `/register`
   - Fill in name, email, password, and select a role
   - You'll be automatically logged in

3. **Login**:
   - Go to `/login`
   - Enter your email and password

4. **Test as Admin**:
   - Register/login as admin
   - Create events from the dashboard
   - View all users
   - Assign trainers to events

5. **Test as Student**:
   - Register/login as student
   - Browse events
   - Register for events
   - Submit feedback for registered events

6. **Test as Trainer**:
   - Register/login as trainer
   - View assigned events (after admin assigns you)
   - Upload materials for events

## MongoDB Connection

The application is configured to connect to MongoDB Atlas:
```
mongodb+srv://joshithareddyavutu_db_user:bhargavi@college-event12.xdips9z.mongodb.net/?appName=College-event12
```

The connection is automatically established when the backend server starts.

## Troubleshooting

1. **MongoDB Connection Error**: 
   - Check your internet connection
   - Verify the MongoDB Atlas connection string
   - Ensure MongoDB Atlas allows connections from your IP

2. **CORS Errors**:
   - Make sure the backend is running on port 5000
   - Check that CORS is enabled in `backend/server.js`

3. **JWT Token Errors**:
   - Clear localStorage and login again
   - Check that JWT_SECRET is set in backend

4. **Port Already in Use**:
   - Change the PORT in backend `.env` file
   - Update `API_URL` in `frontend/src/services/api.js` if needed

## Project Structure

```
STACKHACK/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── eventController.js
│   │   ├── feedbackController.js
│   │   ├── materialController.js
│   │   ├── programController.js
│   │   └── userController.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   └── uploadMiddleware.js
│   ├── models/
│   │   ├── Event.js
│   │   ├── Feedback.js
│   │   ├── Material.js
│   │   ├── Program.js
│   │   └── User.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── eventRoutes.js
│   │   ├── feedbackRoutes.js
│   │   ├── materialRoutes.js
│   │   ├── programRoutes.js
│   │   └── userRoutes.js
│   └── server.js
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Dashboard.jsx
    │   │   ├── EventDetail.jsx
    │   │   ├── EventsList.jsx
    │   │   ├── EventsPage.jsx
    │   │   ├── CreateEvent.jsx
    │   │   ├── ProgramsPage.jsx
    │   │   ├── ProgramsList.jsx
    │   │   ├── FeedbackPage.jsx
    │   │   ├── TrainerEvents.jsx
    │   │   ├── UsersPage.jsx
    │   │   ├── Login.jsx
    │   │   ├── Register.jsx
    │   │   └── ProtectedRoute.jsx
    │   ├── context/
    │   │   └── AuthContext.jsx
    │   ├── services/
    │   │   └── api.js
    │   ├── App.jsx
    │   └── main.jsx
    └── package.json
```

## License

ISC

