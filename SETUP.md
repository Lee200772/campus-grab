# Campus Grab - Setup Guide

## 🚀 Quick Start with Docker

The easiest way to get started is using Docker and Docker Compose:

```bash
# Clone the repository
git clone https://github.com/Lee200772/campus-grab.git
cd campus-grab

# Start all services
docker-compose up

# Open in browser:
# Frontend: http://localhost:3000
# Backend API: http://localhost:5000
```

## 📋 Manual Setup (Without Docker)

### Prerequisites
- Node.js 16 or higher
- MongoDB (local or cloud)
- npm or yarn

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file:**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables in `.env`:**
   ```
   MONGODB_URI=mongodb://localhost:27017/campus-grab
   JWT_SECRET=your_secret_key_here
   PORT=5000
   NODE_ENV=development
   ```

5. **Start the backend:**
   ```bash
   npm start
   ```

   Backend will run on http://localhost:5000

### Frontend Setup

1. **Navigate to frontend directory (in a new terminal):**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file:**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables in `.env`:**
   ```
   REACT_APP_API_URL=http://localhost:5000
   REACT_APP_SOCKET_URL=http://localhost:5000
   ```

5. **Start the frontend:**
   ```bash
   npm start
   ```

   Frontend will run on http://localhost:3000

### MongoDB Setup

If you don't have MongoDB installed locally:

**Option 1: Local Installation**
```bash
# macOS
brew install mongodb-community

# Ubuntu
sudo apt-get install -y mongodb

# Start MongoDB
mongod
```

**Option 2: MongoDB Atlas (Cloud)**
1. Go to https://www.mongodb.com/cloud/atlas
2. Create a free account
3. Create a cluster
4. Get connection string
5. Update `MONGODB_URI` in `.env`

## 🎯 First Steps

### 1. Create Test Accounts

**Student Account:**
- Email: student@college.edu
- Password: password123
- Gender: Male (or Female)

**Driver Account:**
- Email: driver@college.edu
- Password: password123
- Gender: Male (or Female)

### 2. Test the System

1. **As a Student:**
   - Login with student account
   - Click "Book a Ride"
   - Select destination
   - Wait for driver assignment

2. **As a Driver:**
   - Login with driver account
   - Go to Driver Dashboard
   - Click "Go Online"
   - Accept ride requests

### 3. Monitor Matching

The system will:
- Group students by destination + gender
- Wait for 4 students or 5-minute timeout
- Assign available driver
- Send car plate via Socket.IO

## 📁 Project Structure

```
campus-grab/
├── backend/
│   ├── models/          # Database models (User, Ride, Driver)
│   ├── routes/          # API routes (auth, rides, drivers)
│   ├── .env.example     # Environment template
│   ├── server.js        # Express + Socket.IO server
│   ├── package.json     # Dependencies
│   └── Dockerfile       # Container setup
├── frontend/
│   ├── src/
│   │   ├── pages/       # React pages (Login, Dashboard, etc.)
│   │   ├── App.js       # Main app with routing
│   │   └── index.js     # React entry point
│   ├── public/
│   │   └── index.html   # HTML entry point
│   ├── .env.example     # Environment template
│   ├── package.json     # Dependencies
│   └── Dockerfile       # Container setup
├── docker-compose.yml   # Multi-container setup
└── README.md            # Documentation
```

## 🔧 Troubleshooting

### "Cannot connect to MongoDB"
- Check if MongoDB is running
- Verify `MONGODB_URI` in `.env`
- Try resetting MongoDB: `mongod --repair`

### "CORS errors"
- Make sure backend is running on port 5000
- Check `REACT_APP_API_URL` in frontend `.env`

### "Socket.IO not connecting"
- Ensure backend is running
- Check `REACT_APP_SOCKET_URL` in frontend `.env`
- Look at browser console for errors

### "Port already in use"
```bash
# Kill process on port 3000 (frontend)
lsof -ti:3000 | xargs kill -9

# Kill process on port 5000 (backend)
lsof -ti:5000 | xargs kill -9
```

## 🧪 Testing API Endpoints

Use **Postman** or **curl** to test:

### Register User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "studentID": "STU123",
    "email": "john@college.edu",
    "phone": "1234567890",
    "gender": "male",
    "password": "password123"
  }'
```

### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@college.edu",
    "password": "password123"
  }'
```

### Create Ride Request
```bash
curl -X POST http://localhost:5000/api/rides/request \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "user_id_here",
    "destination": "Library",
    "gender": "male"
  }'
```

## 📚 Database Collections

### Users
- `_id`: ObjectId
- `name`: String
- `studentID`: String
- `email`: String
- `phone`: String
- `gender`: "male" | "female"
- `role`: "student" | "driver"
- `password`: String (hashed)

### Rides
- `_id`: ObjectId
- `groupId`: String (UUID)
- `members`: [ObjectId] (User IDs)
- `destination`: String
- `genderType`: "male" | "female"
- `status`: "pending" | "active" | "completed"
- `driverId`: ObjectId
- `plateNumber`: String
- `createdAt`: Date
- `matchedAt`: Date

### Drivers
- `_id`: ObjectId
- `userId`: ObjectId (ref: User)
- `carModel`: String
- `plateNumber`: String
- `status`: "available" | "busy" | "offline"
- `totalRides`: Number
- `rating`: Number (default: 5)

## 🚀 Deployment

### Deploy to Heroku

1. **Backend:**
```bash
heroku login
heroku create your-campus-grab-backend
git push heroku main
```

2. **Frontend (Vercel/Netlify):**
```bash
npm run build
# Deploy the build/ folder to Vercel or Netlify
```

### Deploy with Docker

1. **Build images:**
```bash
docker build -t campus-grab-backend ./backend
docker build -t campus-grab-frontend ./frontend
```

2. **Push to Docker Hub:**
```bash
docker tag campus-grab-backend username/campus-grab-backend
docker push username/campus-grab-backend
```

## 📞 Support & Issues

If you encounter any issues:
1. Check the troubleshooting section above
2. Review console errors (F12 in browser)
3. Open an issue on GitHub
4. Check MongoDB connection

## 📄 License

MIT License - feel free to use for your college project!

---

**Happy coding! 🚀 Let's make college transportation better!**
