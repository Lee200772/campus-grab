# Campus Grab - College Ride Sharing System

A modern MERN stack application for automatic ride-sharing within college campuses. The system groups students by destination and gender, assigns cars automatically, and provides real-time notifications.

## 🎯 Features

- **Smart Matching Engine**: Groups students by destination + gender
- **Real-time Notifications**: Instant car plate updates via Socket.io
- **Gender-Based Grouping**: Separate cars for different genders
- **Max 4 Passengers**: Hard-coded capacity limit per vehicle
- **Automatic Assignment**: 5-minute timeout for ride grouping
- **Driver Dashboard**: For student-drivers to accept rides
- **Responsive UI**: Works on desktop and mobile

## 🛠️ Tech Stack

- **Frontend**: React.js, Tailwind CSS, Socket.io Client
- **Backend**: Node.js, Express.js, Socket.io
- **Database**: MongoDB
- **Authentication**: JWT (College Email)
- **Maps**: Google Maps API
- **Deployment**: Docker, Docker Compose

## 📋 Project Structure

```
campus-grab/
├── frontend/           # React application
├── backend/            # Express API & Socket.io server
├── docker-compose.yml  # Container orchestration
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- MongoDB (local or Atlas)
- Docker & Docker Compose (optional)

### Option 1: Using Docker (Easiest)
```bash
docker-compose up
# Frontend: http://localhost:3000
# Backend: http://localhost:5000
```

### Option 2: Manual Setup

**Backend:**
```bash
cd backend
npm install
npm start
```

**Frontend:**
```bash
cd frontend
npm install
npm start
```

## 📝 Environment Variables

Create `.env` files:

**backend/.env**
```
MONGODB_URI=mongodb://localhost:27017/campus-grab
JWT_SECRET=your_secret_key
PORT=5000
GEMINI_API_KEY=your_gemini_key
```

**frontend/.env**
```
REACT_APP_API_URL=http://localhost:5000
REACT_APP_SOCKET_URL=http://localhost:5000
```

## 🔄 How It Works

1. **Student Booking**: Fill form with name, gender, destination, phone
2. **Waiting Room**: Request enters matching pool
3. **Grouping**: System creates buckets by destination + gender
4. **Trigger**: When 4 students matched OR 5-minute timeout
5. **Driver Assignment**: Available driver assigned to group
6. **Notification**: All students get car plate instantly via Socket.io
7. **Ride Complete**: Mark ride as completed

## 📊 Database Schema

### Users Collection
```javascript
{
  _id: ObjectId,
  name: String,
  studentID: String,
  email: String,
  gender: String, // "male" or "female"
  phone: String,
  role: String, // "student" or "driver"
  createdAt: Date
}
```

### Rides Collection
```javascript
{
  _id: ObjectId,
  groupId: String,
  members: [String], // User IDs
  destination: String,
  genderType: String, // "male", "female"
  status: String, // "pending", "active", "completed"
  driverId: String,
  createdAt: Date,
  matchedAt: Date
}
```

### Drivers Collection
```javascript
{
  _id: ObjectId,
  userId: String,
  carModel: String,
  plateNumber: String,
  status: String, // "available", "busy"
  createdAt: Date
}
```

## 🔐 Safety Rules

- ✅ Girls grouped only with girls (gender filter)
- ✅ Boys grouped only with boys unless specified
- ✅ Max 4 passengers per vehicle (hard-coded)
- ✅ Same destination requirement for grouping
- ✅ College email verification only
- ✅ Real-time tracking and notifications

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For issues or questions, please open a GitHub issue or contact the development team.

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

---

**Made with ❤️ for your college community**
