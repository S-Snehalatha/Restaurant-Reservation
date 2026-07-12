# Login Fix - Startup Instructions

## Step 1: Start the Backend Server

Open a PowerShell terminal and run:

```bash
cd "C:\Users\ADMIN\Downloads\restaurant-reservation-system\restaurant-reservation-system\backend"
npm run dev
```

You should see:
```
Server running in development mode on port 5000
MongoDB connected...
```

## Step 2: Start the Frontend Server (in a NEW terminal)

Open another PowerShell terminal and run:

```bash
cd "C:\Users\ADMIN\Downloads\restaurant-reservation-system\restaurant-reservation-system\frontend"
npm run dev
```

You should see:
```
VITE v... ready in ... ms

➜  Local:   http://localhost:5173/
```

## Step 3: Test Login

1. Open your browser to: `http://localhost:5173`
2. Click on **Login** button
3. Enter:
   - **Email**: admin@restaurant.com
   - **Password**: Admin@123
4. Click **Log in**

## If Login Still Fails

**Check these things:**

1. **Backend running?** - Look for "Server running on port 5000" in backend terminal
2. **Frontend running?** - Look for "Local: http://localhost:5173" in frontend terminal
3. **API URL correct?** - Frontend should connect to `http://localhost:5000/api`
4. **Browser console** - Press F12 and look for errors in the Console tab
5. **Backend logs** - Look for [LOGIN] messages in backend terminal

## Credentials for Testing

**Admin Account:**
- Email: admin@restaurant.com
- Password: Admin@123

**To Create New Customer Account:**
1. Click "Sign up" on the login page
2. Enter any name, email, and password (min 6 chars)
3. Click "Sign up"
4. You can then login with that account

## Common Issues

| Issue | Solution |
|-------|----------|
| "Connection refused" | Backend not running - run `npm run dev` in backend folder |
| "CORS error" | Make sure backend is on port 5000 and frontend on 5173 |
| "Invalid email or password" | Check email/password are typed correctly |
| "Email already exists" | Use a different email for signup |
| Blank error message | Check browser console (F12) for details |
