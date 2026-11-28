# 🏕️ Natours - Tour Booking Platform

A **Full Stack Tour Booking Platform** built by following [Jonas Schmedtmann's Node.js course](https://www.udemy.com/course/nodejs-express-mongodb-bootcamp/).

This project is a comprehensive practical application developed from scratch, using **Node.js, Express.js, MongoDB, and Pug**. It provides a platform where users can explore tours, manage their accounts, read and write reviews, and book their favorite trips.

The project covers the complete development journey, from setting up the application and designing the backend architecture to implementing advanced features, integrating third-party services, and preparing the application for deployment.

---

## ✨ Main Features

### 🏕️ Tour Management

- Browse available tours.
- View detailed information about individual tours.
- Display tour information dynamically.
- Manage tour data through dedicated backend controllers and routes.
- Support tour images and related information.

### 🔐 Authentication & Authorization

- User registration and login.
- Secure password hashing using Bcrypt.
- Authentication using JSON Web Tokens (JWT).
- Cookie-based authentication.
- Protected routes for authenticated users.
- Role-based access control.
- Password reset functionality.
- User account management.

### ⭐ Reviews & Ratings

- Create reviews for tours.
- Display tour reviews and ratings.
- Associate reviews with users and tours.
- Manage review-related operations.

### 📅 Booking System

- Book available tours.
- Associate bookings with users and tours.
- Handle booking-related operations.
- Integrate payment processing.

### 💳 Payment Integration

- Integrate Stripe for online payments.
- Handle payment-related operations.
- Process booking payments through Stripe.

### 👤 User Account Management

- View and update user information.
- Update profile details.
- Upload and manage profile pictures.
- Change account passwords.

### 🖼️ Image Uploading & Processing

- Handle image uploads using Multer.
- Process and resize images using Sharp.
- Manage tour and user images.
- Store and serve uploaded images.

### 📧 Email Functionality

- Send emails using Nodemailer.
- Support email-related application workflows.
- Generate email content using HTML-to-text conversion.
- Use Pug templates for dynamic email content.

---

## 🏗️ Backend Architecture

The application follows a structured backend architecture inspired by the **MVC (Model-View-Controller)** pattern.

The code is organized into separate components to keep the application maintainable, reusable, and easier to extend.

| Component | Responsibility |
|---|---|
| 📦 Models | Define database schemas and data relationships using Mongoose. |
| 🎮 Controllers | Handle application logic and process incoming requests. |
| 🛣️ Routes | Define application endpoints and connect them to controllers. |
| 🧩 Middleware | Handle authentication, authorization, security, and request processing. |
| 🏭 Factory Functions | Provide reusable controller functions for common CRUD operations. |
| 🛠️ Utils | Contain reusable helper functions, error handling, and API utilities. |
| 🎨 Views | Render dynamic pages using Pug templates. |
| 🌐 Public | Store frontend assets such as CSS, JavaScript, and images. |

### 🔄 Application Flow

1. A client sends an HTTP request.
2. Express receives the request and passes it through the configured middleware.
3. The router identifies the appropriate endpoint.
4. The controller executes the required application logic.
5. Models interact with MongoDB through Mongoose when database operations are needed.
6. The application returns a response or renders a dynamic Pug page.

### 🧩 Reusable Backend Utilities

The project includes reusable utility modules to simplify backend development:

- **handleFactory.js** – Reusable controller functions for common CRUD operations, reducing code duplication.
- **apiFeatures.js** – Handles advanced API features such as filtering, sorting, field limiting, and pagination.
- **appError.js** – Custom error class for structured application errors.
- **catchAsync.js** – Reusable function for handling errors in asynchronous controller functions.
- **email.js** – Centralizes email-related functionality.

### ⚠️ Centralized Error Handling

The application uses a centralized error-handling approach to manage application errors consistently.

This includes:

- Custom application error classes.
- Handling asynchronous errors.
- Centralized error middleware.
- Consistent error responses.

---

## 🗄️ Database & Data Modeling

The application uses **MongoDB** as its database and **Mongoose** as its Object Data Modeling (ODM) library.

The database layer handles application data and relationships between different entities.

Main application entities include:

- 🏕️ Tours
- 👤 Users
- ⭐ Reviews
- 📅 Bookings

Mongoose is used to define schemas, validate data, and manage relationships between application models.

---

## 🔎 Advanced API Features

The project implements reusable API features to make data retrieval more flexible and efficient.

Using the `apiFeatures.js` utility, the application supports:

- **Filtering** – Filter results based on specific query parameters.
- **Sorting** – Sort results using selected fields.
- **Field Limiting** – Select specific fields to include in API responses.
- **Pagination** – Divide large result sets into manageable pages.

These features help create more flexible and efficient RESTful APIs.

---

## 🛡️ Security & Performance

The project uses several security and performance-related packages to improve application protection and request handling.

| Technology | Purpose |
|---|---|
| 🔐 Helmet | Set security-related HTTP headers. |
| 🚦 Express Rate Limit | Limit repeated requests and help prevent abuse. |
| 🧹 Express Mongo Sanitize | Protect against MongoDB query injection. |
| 🛡️ HPP | Help protect against HTTP Parameter Pollution. |
| 🔍 XSS Clean | Help prevent Cross-Site Scripting attacks. |
| 🔒 Bcrypt | Hash user passwords securely. |
| 🎫 JSON Web Token | Handle user authentication. |
| ⚡ Compression | Compress HTTP responses to improve performance. |
| 🍪 Cookie Parser | Parse cookies attached to incoming requests. |
| 📝 Validator | Validate and sanitize input data. |

---

## 🎨 Frontend & Server-Side Rendering

The application uses **Pug** as its template engine to render dynamic HTML pages on the server.

Frontend functionality is integrated with the backend using JavaScript and Axios.

Main technologies:

- **Pug** – Dynamic server-side HTML rendering.
- **JavaScript** – Frontend interactions and application functionality.
- **Axios** – Sending HTTP requests from the frontend.
- **Parcel** – Bundling frontend JavaScript.
- **HTML & CSS** – Structuring and styling the interface.

The project also uses reusable Pug templates and partials to organize page layouts and avoid repeating markup.

---

## 🛠️ Technologies & Tools

### Backend
- 🟢 **Node.js** – JavaScript runtime environment.
- 🚂 **Express.js** – Backend web framework.
- 🗄️ **MongoDB** – NoSQL database.
- 📦 **Mongoose** – MongoDB object modeling.

### Authentication & Security
- 🔐 **JSON Web Token (JWT)**
- 🔒 **Bcrypt**
- 🛡️ **Helmet**
- 🚦 **Express Rate Limit**
- 🧹 **Express Mongo Sanitize**
- **HPP & XSS Clean**
- **Validator**

### Frontend
- 🎨 **Pug**
- ⚡ **JavaScript**
- 🔗 **Axios**
- 📦 **Parcel**

### Integrations & Utilities
- 💳 **Stripe** – Payment processing.
- 📧 **Nodemailer** – Email functionality.
- 🖼️ **Multer** – File uploading.
- ✂️ **Sharp** – Image processing.
- 📝 **Morgan** – HTTP request logging.
- 🔄 **Method Override** – Supporting HTTP method overrides.
- 📄 **HTML-to-Text** – Converting HTML content into plain text.

### Development Tools
- 🔧 **Nodemon** – Automatic server restarting.
- 🧹 **ESLint** – Code linting.
- ✨ **Prettier** – Code formatting.
- 🐞 **ndb** – Debugging Node.js applications.
- 📦 **NPM** – Package management.

---
## 📂 Project Structure

```text
Natours-Tour-Booking-Platform/
│
├── 📁 controllers/
│   ├── authController.js
│   ├── bookingController.js
│   ├── errorController.js
│   ├── handleFactory.js
│   ├── reviewController.js
│   ├── tourController.js
│   ├── userController.js
│   └── viewsController.js
│
├── 📁 dev-data/
│   ├── 📁 data/
│   │   ├── import-dev-data.js
│   │   ├── reviews.json
│   │   ├── tour5.js
│   │   ├── tours-simple.json
│   │   ├── tours.json
│   │   └── users.json
│   │
│   ├── 📁 img/
│   │
│   └── 📁 templates/
│       ├── accountTemplate.pug
│       ├── emailTemplate.pug
│       ├── errorTemplate.pug
│       ├── loginTemplate.pug
│       ├── tourCardTemplate.pug
│       └── tourTemplate.pug
│
├── 📁 models/
│   ├── bookingModel.js
│   ├── reviewModel.js
│   ├── tourModel.js
│   └── userModel.js
│
├── 📁 public/
│   ├── 📁 css/
│   ├── 📁 img/
│   ├── 📁 js/
│   ├── overview.html
│   └── tour.html
│
├── 📁 routes/
│   ├── bookingRoutes.js
│   ├── reviewRoutes.js
│   ├── tourRoutes.js
│   ├── userRoutes.js
│   └── viewRouter.js
│
├── 📁 utils/
│   ├── apiFeatures.js
│   ├── appError.js
│   ├── catchAsync.js
│   └── email.js
│
├── 📁 views/
│   ├── 📁 admin/
│   │   ├── editTour.pug
│   │   ├── manageBookings.pug
│   │   ├── manageReviews.pug
│   │   ├── manageTours.pug
│   │   └── manageUsers.pug
│   │
│   ├── 📁 email/
│   │   ├── _style.pug
│   │   ├── baseEmail.pug
│   │   ├── passwordReset.pug
│   │   └── welcome.pug
│   │
│   ├── _footer.pug
│   ├── _header.pug
│   ├── _reviewCard.pug
│   ├── account.pug
│   ├── base.pug
│   ├── error.pug
│   ├── login.pug
│   ├── overview.pug
│   ├── signup.pug
│   └── tour.pug
│
├── 📄 .eslintrc.json
├── 📄 .gitignore
├── 📄 .prettierrc
├── 📄 app.js
├── 📄 database.js
├── 📄 package.json
├── 📄 package-lock.json
├── 📄 server.js
└── 📄 README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/nooody2005/Natours-Tour-Booking-Platform.git
```

### 2️⃣ Navigate to the Project Directory

```bash
cd Natours-Tour-Booking-Platform
```

### 3️⃣ Install Dependencies

```bash
npm install
```

### 4️⃣ Configure Environment Variables

Create a `.env` file in the root directory and configure the required environment variables.

These may include:

- Application environment and port.
- MongoDB connection details.
- JWT configuration.
- Email service credentials.
- Stripe API keys.

Use the variable names expected by the application configuration.

### 5️⃣ Run the Application

**Development Mode:**

```bash
npm run start:dev
```

**Production Start Script:**

```bash
npm start
```

---

## 🚀 Build & Deployment

The project includes scripts and configurations for preparing the application for production.

### Development Server

```bash
npm run start:dev
```

Uses Nodemon to automatically restart the server when changes are detected.

### Frontend JavaScript Build

```bash
npm run build:js
```

Uses Parcel to bundle the frontend JavaScript.

### Frontend JavaScript Watch

```bash
npm run watch:js
```

Watches frontend JavaScript files and rebuilds the bundle when changes occur.

### Production Configuration

The project includes a production environment script:

```bash
npm run start:prod
```

Environment variables and production configuration are used to prepare the application for deployment.

---

## 📚 What I Learned

Through building this project, I gained practical experience in:

### Backend Development
- 🟢 Building full-stack applications using Node.js and Express.
- 🏗️ Structuring backend applications using MVC architecture.
- 🛣️ Designing RESTful APIs and organizing application routes.
- 🧩 Building reusable middleware.
- 🏭 Applying the Factory Pattern to create reusable CRUD controller functions.
- ⚡ Handling asynchronous operations using Promises and Async/Await.

### Database & API Development
- 🗄️ Designing MongoDB schemas and managing relationships with Mongoose.
- 🔎 Implementing advanced API features such as filtering, sorting, field limiting, and pagination.
- 📦 Working with database models and reusable data-handling functions.

### Authentication & Security
- 🔐 Implementing authentication and authorization using JWT.
- 🔒 Hashing passwords and protecting user accounts.
- 🛡️ Applying security best practices.
- ⚠️ Building centralized error handling and custom error classes.
- 🔄 Handling asynchronous errors using reusable utility functions.

### Frontend & Integrations
- 🎨 Rendering dynamic pages using Pug.
- 🔗 Connecting frontend JavaScript with backend APIs.
- 🖼️ Uploading and processing images.
- 📧 Integrating email functionality.
- 💳 Integrating third-party payment services using Stripe.

### Development & Deployment
- ⚙️ Managing development and production environments.
- 📦 Bundling frontend assets using Parcel.
- 🐞 Debugging and maintaining Node.js applications.
- 🚀 Preparing and deploying a Node.js application.

---

## 🎓 Learning Resource

This project was developed as part of my practical learning journey through:

**[Node.js, Express, MongoDB & More: The Complete Bootcamp – Jonas Schmedtmann](https://www.udemy.com/course/nodejs-express-mongodb-bootcamp/)**

I followed the course step by step, implementing the application from the initial setup through its backend architecture, frontend integration, advanced features, and deployment.

---

## 🎯 Project Purpose

Natours represents one of the major milestones in my journey toward becoming a Backend Developer.

It gave me the opportunity to move beyond isolated exercises and apply multiple backend concepts together in a structured, real-world application.

From building RESTful APIs and managing databases to implementing authentication, reusable controllers, advanced API features, payments, security, and deployment, this project helped me understand how complete backend applications are designed and developed.

**Learning by building, improving through practice, and turning concepts into real applications! 💙🚀**
