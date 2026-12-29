# Plantly – E-commerce Web Application

## Overview

Plantly is a full-stack e-commerce web application developed to provide customers with an online platform to browse and purchase plants. It includes a dedicated admin panel for managing products, categories, customers and orders.

## Features

### User Features
- User registration and login
- OTP-based account verification
- Forgot password and password reset
- Browse products and view product details
- Shopping cart management
- Wishlist management
- User profile and address management
- Checkout and order placement
- Online payment integration using Razorpay
- Coupon application
- Order tracking, cancellation and return requests
- Wallet functionality
- Downloadable order invoices

### Admin Features
- Admin authentication
- Dashboard
- Customer management
- Product management (add, edit, delete and block)
- Category management
- Order management and status updates
- Coupon management

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript, EJS, Bootstrap
- **Backend:** Node.js, Express.js
- **Database:** MongoDB, Mongoose
- **Authentication:** Session-based authentication, bcrypt
- **Payment Gateway:** Razorpay
- **Other Tools:** Multer, Nodemailer, Chart.js, Git, GitHub

## Architecture

The application follows the Model-View-Controller (MVC) architectural pattern.

- **Models:** Manage database schemas and data operations.
- **Views:** EJS templates for rendering application pages.
- **Controllers:** Handle application logic and requests.
- **Routes:** Define user and admin application endpoints.
- **Middlewares:** Handle authentication and access control.

## Installation and Setup

1. Clone the repository:

   `git clone https://github.com/fousikashmir/plantly.git`

2. Navigate to the project directory:

   `cd plantly`

3. Install dependencies:

   `npm install`

4. Configure the required environment variables in a local `.env` file.

5. Start the application:

   `npm start`

## Learning Outcomes

- Developed a full-stack e-commerce application.
- Practised MVC architecture and backend development.
- Implemented user authentication and authorization.
- Worked with MongoDB database operations.
- Integrated online payment functionality.
- Developed separate user and admin workflows.
