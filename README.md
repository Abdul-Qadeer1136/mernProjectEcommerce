# mernProjectEcommerce

A full-stack ecommerce application built with MongoDB, Express, React, and Node.js.

## 🚀 Setup Instructions

### 1. Configure Environment Variables

Edit `backend/config/config.env` and fill in **all** the values:

| Variable | Description |
|----------|-------------|
| `MONGO_URI` | Your MongoDB Atlas connection string |
| `JWT_SECRET` | Any long random string (e.g. `mysupersecretkey123`) |
| `JWT_EXPIRE` | Token expiry e.g. `5d` |
| `COOKIE_EXPIRE` | Cookie expiry in days e.g. `5` |
| `CLOUDINARY_NAME` | From cloudinary.com dashboard |
| `CLOUDINARY_API_KEY` | From cloudinary.com dashboard |
| `CLOUDINARY_API_SECRET` | From cloudinary.com dashboard |
| `STRIPE_API_KEY` | Stripe **publishable** key (pk_test_...) |
| `STRIPE_SECRET_KEY` | Stripe **secret** key (sk_test_...) |
| `SMPT_SERVICE` | e.g. `gmail` |
| `SMPT_MAIL` | Your Gmail address |
| `SMPT_PASSWORD` | Gmail App Password (not your login password) |
| `SMPT_HOST` | `smtp.gmail.com` |
| `SMPT_PORT` | `465` |

### 2. Install Dependencies

```bash
# Install backend dependencies (from root)
npm install

# Install frontend dependencies
cd frontend && npm install
```

### 3. Run the App

```bash
# Development — run backend only (from root)
npm run dev

# In a separate terminal — run frontend
cd frontend && npm start
```

The backend runs on **http://localhost:5000**  
The frontend runs on **http://localhost:3000**

## ⚠️ Important Notes

- **Never commit `config.env`** to GitHub — it contains secrets. It's already in `.gitignore`.
- For Gmail SMTP, use an **App Password**, not your regular Gmail password. Enable it at: myaccount.google.com → Security → App Passwords.
- For Stripe testing, use test keys (`pk_test_...` / `sk_test_...`) and test card `4242 4242 4242 4242`.
