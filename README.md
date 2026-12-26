# 🛍️ Forever – Full-Stack MERN E-Commerce Platform

Forever is a full-stack e-commerce web application built using the MERN stack (MongoDB, Express.js, React.js, and Node.js). It provides a seamless online shopping experience with user authentication, product browsing, shopping cart management, order processing, and secure payment integration.

The platform also includes a dedicated admin dashboard for managing products, orders, and store operations.

## ✨ Features

### 👤 User Features

- **User Authentication:** Secure registration and login using JWT authentication.
- **Product Browsing:** Explore available products and latest collections.
- **Product Details:** View product descriptions, prices, categories, and images.
- **Shopping Cart:** Add products, select sizes, and manage cart items.
- **Order Management:** Place orders and view order history.
- **Secure Payments:** Integrated Stripe and Razorpay payment gateways.
- **Responsive Design:** User-friendly interface across different screen sizes.

### 🔐 Admin Features

- **Admin Authentication:** Secure admin login and access control.
- **Product Management:** Add, view, update, and delete products.
- **Image Uploads:** Upload and manage product images.
- **Order Management:** View customer orders and update order statuses.
- **Dashboard:** Manage store operations through a dedicated admin interface.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| State Management | Redux / Context API |
| Authentication | JWT, bcrypt |
| API Development | REST APIs, Axios |
| Image Management | Cloudinary, Multer |
| Payment Integration | Stripe, Razorpay |
| Deployment | Vercel |
| Version Control | Git, GitHub |

## 🏗️ Project Architecture

The application is divided into three main modules:

```text
forever-main/
│
├── frontend/          # Customer-facing React application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   └── assets/
│   └── package.json
│
├── admin/              # Admin dashboard
│   ├── src/
│   └── package.json
│
├── backend/            # Node.js and Express APIs
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── package.json
│
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB (local instance or MongoDB Atlas)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/deepti3004/forever-main.git
```

### 2. Navigate to the Project

```bash
cd forever-main
```

### 3. Install Dependencies

Install dependencies separately for all three modules.

**Frontend:**

```bash
cd frontend
npm install
```

**Admin:**

```bash
cd ../admin
npm install
```

**Backend:**

```bash
cd ../backend
npm install
```

### 4. Configure Environment Variables

Create the required `.env` files in the respective directories.

Example backend configuration:

```env
PORT=4000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret

STRIPE_SECRET_KEY=your_stripe_secret_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_secret
```

Configure the frontend and admin environment variables with the backend API URL as required by the application.

**Note:** Environment variable names and port numbers must match the actual configuration in the source code. Never commit API keys or credentials.

### 5. Run the Application

Open separate terminals for each module.

**Start the Backend:**

```bash
cd backend
npm run dev
```

**Start the Frontend:**

```bash
cd frontend
npm run dev
```

**Start the Admin Dashboard:**

```bash
cd admin
npm run dev
```

Check each module's `package.json` for its available scripts.

## 🔄 Application Workflow

1. Users register or log in to the platform.
2. Users browse products and view product details.
3. Products are added to the shopping cart.
4. Users proceed to checkout and select a payment method.
5. The backend processes orders and payment requests.
6. Order information is stored in MongoDB.
7. Administrators manage products and track customer orders through the admin dashboard.

## 🔒 Security

- JWT-based authentication.
- Password hashing using bcrypt.
- Protected routes and admin authorization.
- Environment-based configuration for sensitive credentials.
- Payment gateway integration.

## 📚 Key Learning Outcomes

- Developed frontend components and pages using React.js.
- Built RESTful APIs using Node.js and Express.js.
- Worked with MongoDB for data storage and management.
- Implemented authentication and authorization workflows.
- Integrated shopping cart and order management functionality.
- Worked with payment gateway integrations.
- Handled image uploads using Cloudinary and Multer.
- Gained practical experience with full-stack application development.

## ⭐ Show Your Support

If you find this project interesting, consider giving the repository a star!

---

*Built with React.js, Node.js, Express.js, and MongoDB.*
