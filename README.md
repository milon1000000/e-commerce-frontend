# eKart — Full-Stack E-Commerce Platform

eKart is a full-stack online shopping platform where customers can browse, search, and filter products with a persistent shopping cart and SSLCommerz online payment, while administrators manage products, orders, and 30-day sales analytics.

- **Live Demo:** [e-commerce-frontend-9dce.onrender.com](https://e-commerce-frontend-9dce.onrender.com)
- **Repository:** [e-commerce-frontend](https://github.com/milon1000000/e-commerce-frontend)

---

## Key Features

- **Product Discovery & Filtering:** Real-time keyword search combined with category, brand, and price-range filters.
- **Shopping Cart & Checkout:** Persistent cart synchronization, atomic stock updates, and SSLCommerz payment gateway integration with server-side validation.
- **Admin Portal & Analytics:** Multi-image product creation, order and user management, and 30-day sales analytics charts.

---

## Tech Stack

- **Frontend:** React, Tailwind CSS
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Payment Gateway:** SSLCommerz

---

## Environment Variables

Create a `.env` file for frontend (and backend if running locally):

```env
# Frontend (.env)
VITE_API_URL=http://localhost:5000/api

# Backend (.env)
PORT=5000
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/ekart_db
JWT_SECRET=your_jwt_secret
SSLCOMMERZ_STORE_ID=your_store_id
SSLCOMMERZ_STORE_PASSWD=your_store_password
CLIENT_URL=http://localhost:5173
```

---

## Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/milon1000000/e-commerce-frontend.git
cd e-commerce-frontend

# 2. Install dependencies
npm install

# 3. Configure environment variables
# Add .env using the example above

# 4. Start the development server
npm run dev
```

---

## Author

**Md. Mahinur Rahman Milon**
- Portfolio: [milon-protfolio-omega-self.vercel.app](https://milon-protfolio-omega-self.vercel.app/)
- GitHub: [@milon1000000](https://github.com/milon1000000)
- LinkedIn: [md-mahinur-rahman-milon](https://www.linkedin.com/in/md-mahinur-rahman-milon-a70748317)
