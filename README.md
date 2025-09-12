# GEMBasket - Full-Stack Grocery Delivery Application

GEMBasket is a complete, full-stack MERN (MongoDB, Express, React, Node.js) application designed to simulate a modern online grocery delivery service. It features a rich customer-facing frontend, a secure and robust backend API, and a dedicated admin panel for seamless management.

# %✨ Key Features
#🛒 Customer Frontend (/frontend)
Product Discovery: Browse a wide range of products with search and category filtering.
<br>
Dynamic Shopping Cart: Add, remove, and update item quantities with real-time calculations.
<br>
Secure Authentication: User registration and login system powered by JSON Web Tokens (JWT).
<br>
Seamless Checkout: Supports both Cash on Delivery (COD) and secure online payments via Stripe.
<br>
Order History: Registered users can view their past orders and track their status.
<br>
Responsive Design: Fully functional and beautiful on both desktop and mobile devices.

#### ⚙️ Backend API (/backend)
RESTful API: A well-structured API built with Node.js and Express.
<br>
MongoDB Database: Utilizes Mongoose for elegant data modeling of users, products, carts, and orders.
<br>
JWT Authentication: Secure middleware protects sensitive routes, ensuring users can only access their own data.
<br>
Image Uploads: Handles product image uploads using multer, storing files on the server.
<br>
Stripe Integration: Manages the entire online payment lifecycle, from creating checkout sessions to securely verifying payment completion.
<br>
Server-Side Logic: Enforces business rules and calculates order totals on the server to prevent client-side manipulation.

#### 📊 Admin Panel (/admin)
Product Management (CRUD): A dedicated interface to Create, Read, Update, and Delete products in the inventory, including image uploads.
<br>
Order Management: View all customer orders in a centralized dashboard.
<br>
Update Order Status: Easily update the status of an order (e.g., from 'Processing' to 'Shipped').
<br>
Dashboard Analytics: Quick overview of key metrics like total orders, pending payments, and more.

#### 🚀 Tech Stack

Area	Technologies
Frontend	React, React Router, Axios, Tailwind CSS
<br>
Backend	Node.js, Express.js, MongoDB
<br>
Database	MongoDB with Mongoose
<br>
Authentication	JSON Web Tokens (JWT), bcrypt
<br>
Payments	Stripe API
<br>
File Handling	Multer for image uploads

📂 Project Structure
The project is organized as a monorepo with three distinct parts:
code
<br>
├── 📁 admin/      # The React Admin Panel
<br>
├── 📁 backend/    # The Node.js & Express API Server
<br>
└── 📁 frontend/   # The React Customer-Facing Application

## 🛠️ Getting Started
Follow these instructions to get the project up and running on your local machine.

Prerequisites

Node.js (v16 or later)
<br>
npm or yarn
<br>
MongoDB installed and running locally, or a MongoDB Atlas connection string.
<br>
A Stripe Account to get API keys.

### 1. Clone the Repository
<br>
git clone https://github.com/Animeshsingh18/Gem-Basket.git
<br>

### 2. Backend Setup (/backend)
<br>
// Navigate to the backend folder
cd backend

// Install dependencies
<br>
npm install
// Create a .env file in the /backend directory
<br>
// and add the following variables:
<br>
touch .env
<br>

#### backend/.env file:
PORT=4000
MONGO_URI=your_mongodb_connection_string
<br>
JWT_SECRET=this_is_a_strong_secret_for_jwt_tokens
<br>
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key<br>
FRONTEND_URL=http://localhost:5173<br>
// Start the backend server<br>
npm start<br>
The API server will be running on http://localhost:4000.


### 3. Frontend Setup (/frontend)
// Open a new terminal window
cd frontend<br>
npm install<br>
npm run dev<br>
// The customer-facing application will be running on http://localhost:5173.

### 4. Admin Panel Setup (/admin)
// Open a third terminal window
// Navigate to the admin folder
cd admin<br>
npm install<br>
npm run dev<br>
The admin panel will be running on http://localhost:5174.

## 🤝 Contributing
Contributions are welcome! If you have suggestions for improvement, please feel free to fork the repository and submit a pull request.<br>
Fork the Project<br>
1. Create your Feature Branch<br>
2. Commit your Changes <br>
3. Push to the Branch <br>
4. Open a Pull Request

### 📧 Contact
Animesh Singh - animesh0517@gmail.com
