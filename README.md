# E-Commerce Website

An e-commerce web application that allows users to browse products, add items to cart, and place orders. This project focuses on building core e-commerce functionality with a clean UI and proper frontend–backend interaction.

---

## Features

* User-friendly product listing
* Product details page
* Add to cart and remove from cart functionality
* Cart summary with total price
* User authentication (login / signup)
* Responsive design for different screen sizes


## Tech Stack

### Frontend

* HTML
* CSS
* JavaScript
* React.js

### Backend

* Node.js
* Express.js

### Database

* MongoDB

### Tools & Others

* Git & GitHub – Version control
* npm – Package management
* REST APIs – Client-server communication
* Environment Variables (.env)

---

## Project Structure

```
e-commerce/
├── client/          # Frontend code
├── server/          # Backend code
├── models/          # Database schemas
├── routes/          # API routes
├── controllers/     # Business logic
├── public/          # Static files
├── .env.example
├── package.json
└── README.md
```

---

## Installation & Setup (Local)

1. Clone the repository

   ```bash
   git clone https://github.com/your-username/e-commerce.git
   cd e-commerce
   ```

2. Install dependencies

   For backend:

   ```bash
   cd server
   npm install
   ```

   For frontend:

   ```bash
   cd client
   npm install
   ```

3. Set up environment variables

   Create a `.env` file in the server folder and add:

   ```env
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
   ```

4. Start the application

   Backend:

   ```bash
   npm run server
   ```

   Frontend:

   ```bash
   npm start
   ```

5. Open the application in your browser at:

   ```
   http://localhost:3000
   ```

---

## Project Status

* Fully functional in local development
* Deployment not configured

---

## Future Improvements

* Payment gateway integration
* Admin dashboard for product management
* Order history and tracking
* Wishlist functionality

---

## Author

Monisha Yadav
GitHub: [https://github.com/monishay20/E-commerce-websit]

---

