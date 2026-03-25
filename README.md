# 📍 Live Location Tracker

A full-stack web application that tracks user location in real-time using Start and Stop functionality. The app captures geographic coordinates (latitude & longitude), records tracking duration, and stores the movement path.

---

## 🚀 Features

- 🔘 Start & Stop tracking
- 📍 Real-time location capture (Latitude & Longitude)
- ⏱️ Tracks total time duration
- 🛣️ Stores user movement path
- 🌐 Frontend + Backend integration

---

## 🛠️ Tech Stack

### Frontend
- HTML
- CSS
- JavaScript
- Browser Geolocation API

### Backend
- Node.js
- Express.js

### Optional (Enhancement)
- Leaflet (for map visualization)
- MongoDB (for data storage)

---

## ⚙️ How It Works

1. User clicks **Start**
   - App captures current location
   - Tracking begins using Geolocation API

2. Location updates are sent to backend continuously

3. User clicks **Stop**
   - Tracking stops
   - Total time is calculated
   - Path data is returned

---

## 📁 Project Structure

tracker-app/
│
├── frontend/
│ ├── index.html
│ └── script.js
│
└── backend/
└── server.js


---

## ▶️ Run Locally

### 1. Clone Repository

git clone https://github.com/your-username/live-location-tracker.git
cd live-location-tracker

###2. Start Backend
cd backend
npm install
node server.js

###3. Run Frontend
Open frontend/index.html in browser
OR use Live Server in VS Code

⚠️ Notes
Allow browser location permission
Works best on localhost (or HTTPS)
Uses in-memory storage (no database yet)

🔥 Future Improvements
🗺️ Show live path on map using Leaflet
💾 Store data in MongoDB
📱 Mobile-friendly UI
🔐 User authentication

💼 Use Case

This project demonstrates real-time tracking, API handling, and full-stack integration, similar to apps like delivery tracking systems.

👩‍💻 Author

Shweta_Bangar(SB)

