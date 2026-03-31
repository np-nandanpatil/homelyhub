Looking at the codebase compared to the existing README, I found several significant discrepancies that require a new README. Here's the corrected version:

# HomelyHub - MERN Stack Airbnb Clone

A full-stack application built with MongoDB, Express.js, React, and Node.js that replicates the core functionality of Airbnb. Users can discover and book unique properties while hosts can list their accommodations.

## Features

### User Features
- 🔐 User authentication (Sign up, Login, Profile management)
- 🏘️ Browse and search properties with advanced filters
- 📅 Make bookings with date selection
- 💳 Secure payment integration with Razorpay
- 📊 View and manage bookings
- 👤 Update profile and change password

### Host Features
- 🏠 List properties with images and detailed information
- 📈 Manage property listings
- 📋 View bookings for their properties

### Admin Features
- 📊 Dashboard with analytics and statistics
- 👥 Manage users and view user details
- 🏘️ Manage all properties on the platform
- 📅 Oversee all bookings
- 💹 View revenue statistics

## Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Payment Gateway**: Razorpay
- **File Upload**: Multer
- **Environment**: dotenv
- **CORS**: Enabled for cross-origin requests

### Frontend
- **Framework**: React 18
- **State Management**: Redux with Redux Thunk
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **Payment**: Razorpay Checkout
- **Styling**: CSS3

## Project Structure

```
homelyhub/
├── Dockerfile
├── Procfile
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Property.js
│   │   └── Booking.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── users.js
│   │   ├── properties.js
│   │   ├── bookings.js
│   │   ├── payments.js
│   │   └── admin.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── validation.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── Navigation.js
│   │   ├── pages/
│   │   │   ├── Home.js
│   │   │   ├── Login.js
│   │   │   ├── Register.js
│   │   │   ├── PropertyDetails.js
│   │   │   ├── Profile.js
│   │   │   ├── Bookings.js
│   │   │   ├── PaymentPage.js
│   │   │   ├── HostProperties.js
│   │   │   ├── CreateProperty.js
│   │   │   └── AdminDashboard.js
│   │   ├── redux/
│   │   │   ├── store.js
│   │   │   └── slices/
│   │   │       ├── authSlice.js
│   │   │       ├── propertySlice.js
│   │   │       └── bookingSlice.js
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── styles/
│   │   └── App.js
│   ├── public/
│   │   ├── index.html
│   │   └── favicon.svg
│   ├── package.json
│   └── .env
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (Local or Atlas)
- Razorpay Account

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create `.env` file from `.env.example`:
   ```
   MONGO_URI=mongodb://localhost:27017/homelyhub
   JWT_SECRET=your_jwt_secret_key
   RAZORPAY_KEY_ID=your_razorpay_key_id
   RAZORPAY_KEY_SECRET=your_razorpay_key_secret
   PORT=5000
   ```

4. **Start MongoDB**
   ```bash
   mongod
   ```

5. **Start the server**
   ```bash
   npm start          # Production mode
   npm run dev        # Development mode with nodemon
   ```

   Server will run on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create `.env` file:
   ```
   REACT_APP_API_URL=http://localhost:5000/api
   ```

4. **Start the application**
   ```bash
   npm start
   ```

   App will run on `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user

### Users
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile
- `PUT /api/users/password` - Change password
- `GET /api/users/bookings` - Get user bookings

### Properties
- `GET /api/properties` - Get all properties (with filters)
- `GET /api/properties/:id` - Get property details
- `POST /api/properties` - Create property (Host only)
- `PUT /api/properties/:id` - Update property
- `DELETE /api/properties/:id` - Delete property

### Bookings
- `GET /api/bookings/user` - Get user bookings
- `GET /api/bookings/property/:propertyId` - Get property bookings
- `GET /api/bookings/:id` - Get booking details
- `POST /api/bookings` - Create booking
- `PUT /api/bookings/:id/cancel` - Cancel booking

### Payments
- `POST /api/payments/create-order` - Create Razorpay payment order
- `POST /api/payments/verify-payment` - Verify payment signature

### Admin
- `GET /api/admin/dashboard` - Get dashboard statistics
- `GET /api/admin/users` - Get all users
- `GET /api/admin/users/:id` - Get user details
- `GET /api/admin/properties` - Get all properties
- `GET /api/admin/bookings` - Get all bookings
- `DELETE /api/admin/users/:id` - Delete user
- `DELETE /api/admin/properties/:id` - Delete property

## User Roles

### Guest (User)
- Browse properties
- Make bookings
- Manage profile and bookings

### Host
- All guest features
- List and manage properties
- View bookings for their properties

### Admin
- Full platform management
- View analytics and statistics
- Manage users, properties, and bookings

## Key Features Implementation

### Authentication System
- JWT-based authentication with secure token storage
- Role-based access control (user, host, admin)
- Password validation and hashing with bcryptjs

### Property Management
- Image upload with Multer
- Advanced property filtering (location, price, amenities)
- Property types: apartment, house, villa, room
- Detailed property information with host details

### Booking System
- Date validation for check-in/check-out
- Guest capacity validation
- Real-time availability checking
- Booking