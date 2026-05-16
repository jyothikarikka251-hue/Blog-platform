A full-stack blogging platform where users can register, log in, create blog posts, and interact through comments.

 Features
User Registration & Login (Authentication)
Create, Edit, Delete Blog Posts
Comment on Posts
Secure API with JWT Authentication
RESTful Backend APIs
MongoDB Database Integration
🛠️ Tech Stack
Frontend
React.js
Axios
React Router DOM
Backend
Node.js
Express.js
MongoDB
Mongoose
JSON Web Token (JWT)
bcrypt.js
 Project Structure
blog-platform/
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── server.js
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   └── App.js
│
└── README.md
⚙️ Installation & Setup
1. Clone the repository
git clone https://github.com/your-username/blog-platform.git
cd blog-platform
2. Setup Backend
cd backend
npm install

Create .env file:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000

Run backend:

npm start
3. Setup Frontend
cd frontend
npm install
npm start
🔗 API Endpoints
Auth Routes
POST /api/auth/register → Register user
POST /api/auth/login → Login user
Post Routes
GET /api/posts → Get all posts
POST /api/posts → Create post
PUT /api/posts/:id → Update post
DELETE /api/posts/:id → Delete post
Comment Routes
GET /api/comments/:postId → Get comments
POST /api/comments → Add comment
 Authentication

This project uses JWT authentication:

Token is generated on login
Stored in localStorage
Sent in headers for protected routes
