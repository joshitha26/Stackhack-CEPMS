# Complete Setup Guide - CEPMS

## Prerequisites
- Node.js (v14 or higher)
- MongoDB Atlas account (or local MongoDB)
- npm or yarn

## Backend Setup

1. **Navigate to backend directory:**
```bash
cd backend
```

2. **Install dependencies:**
```bash
npm install
```

3. **Create `.env` file** (optional, defaults are set):
```env
MONGODB_URI=mongodb+srv://joshithareddyavutu_db_user:bhargavi@college-event12.xdips9z.mongodb.net/?appName=College-event12
JWT_SECRET=your-secret-jwt-key-change-this-in-production
PORT=5000
NODE_ENV=development
```

4. **Create uploads directory:**
```bash
mkdir -p routes/uploads
```

5. **Start the backend server:**
```bash
npm start
```

The backend will run on `http://localhost:5000`

## Frontend Setup

1. **Navigate to frontend directory:**
```bash
cd frontend
```

2. **Install dependencies:**
```bash
npm install
```

3. **Create `.env` file** (optional):
```env
VITE_API_URL=http://localhost:5000/api
```

4. **Start the frontend server:**
```bash
npm run dev
```

The frontend will run on `http://localhost:5173`

## Testing the Connection

1. **Check Backend Health:**
   - Open browser: `http://localhost:5000/api/health`
   - Should return: `{"ok":true,"time":...}`

2. **Check Frontend Connection:**
   - Look for the connection status indicator (green dot) in bottom-right corner
   - Should show "✓ Backend Connected"

3. **Test Authentication:**
   - Go to `http://localhost:5173`
   - Register a new user
   - Login with credentials
   - Should redirect to dashboard

## Common Issues & Solutions

### Issue: CORS Errors
**Solution:** Make sure backend CORS is configured for `http://localhost:5173`

### Issue: MongoDB Connection Failed
**Solution:** 
- Check your internet connection
- Verify MongoDB Atlas connection string
- Ensure IP is whitelisted in MongoDB Atlas

### Issue: 401 Unauthorized
**Solution:**
- Clear browser localStorage
- Login again
- Check JWT_SECRET is set in backend

### Issue: Port Already in Use
**Solution:**
- Change PORT in backend `.env`
- Update `VITE_API_URL` in frontend `.env`

## API Endpoints Summary

### Authentication
- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user

### Events
- `GET /api/events` - Get all events
- `GET /api/events/:id` - Get event by ID
- `POST /api/events` - Create event (admin)
- `PUT /api/events/:id` - Update event (admin)
- `DELETE /api/events/:id` - Delete event (admin)
- `POST /api/events/:id/register` - Register for event (student)

### And many more...

## Project Structure

```
STACKHACK/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
└── frontend/
    ├── src/
    │   ├── components/
    │   ├── context/
    │   ├── services/
    │   └── App.jsx
    └── package.json
```

## Next Steps

1. Create an admin user (register with role="admin")
2. Create departments
3. Create events
4. Test all features end-to-end

