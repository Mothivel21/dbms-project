# 🛒 ShopEasy — E-Commerce Management System

A full-stack e-commerce application built with **Python Flask**, **MySQL**, and **vanilla HTML/CSS**.

---

## 📁 Project Structure

```
ecommerce/
├── app.py                      ← Main Flask application
├── requirements.txt            ← Python dependencies
├── schema.sql                  ← MySQL database schema + sample data
├── README.md                   ← This file
├── static/
│   └── css/
│       └── style.css           ← All styling
└── templates/
    ├── base.html               ← Shared navbar/footer layout
    ├── index.html              ← Home page
    ├── products.html           ← Product listing + search/filter
    ├── product_detail.html     ← Single product page
    ├── login.html              ← Login form
    ├── register.html           ← Registration form
    ├── cart.html               ← Shopping cart
    ├── checkout.html           ← Checkout form
    ├── order_history.html      ← Customer order list
    ├── order_detail.html       ← Single order view
    └── admin/
        ├── base_admin.html     ← Admin sidebar layout
        ├── dashboard.html      ← Analytics overview
        ├── products.html       ← Product management
        ├── product_form.html   ← Add / Edit product
        ├── users.html          ← User list
        ├── orders.html         ← All orders
        └── order_detail.html   ← Order detail + status update
```

---

## ⚙️ Prerequisites

- Python 3.9+
- MySQL 8.0+ (via XAMPP / WAMP / standalone)
- phpMyAdmin (optional, recommended for DB management)

---

## 🚀 Step-by-Step Setup

### Step 1 — Clone / Download the project

Place the `ecommerce/` folder anywhere on your machine.

### Step 2 — Set up the database

1. Start your MySQL server (e.g. start XAMPP → click **Start** next to MySQL).
2. Open **phpMyAdmin** → `http://localhost/phpmyadmin`
3. Click **SQL** tab (top menu).
4. Paste the entire contents of `schema.sql` and click **Go**.
5. You should see a new database called `ecommerce_db` with 5 tables and 8 sample products.

### Step 3 — Configure database credentials

Open `app.py` and update the `DB_CONFIG` block near the top:

```python
DB_CONFIG = {
    'host':     'localhost',
    'user':     'root',       # ← your MySQL username
    'password': '',           # ← your MySQL password (blank for XAMPP default)
    'database': 'ecommerce_db',
}
```

### Step 4 — Install Python dependencies

Open a terminal in the project folder:

```bash
# Create a virtual environment (recommended)
python -m venv venv

# Activate it
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install packages
pip install -r requirements.txt
```

### Step 5 — Start the server

```bash
python app.py
```

You should see:
```
 * Running on http://127.0.0.1:5000
```

### Step 6 — Seed demo users

Visit this URL **once** to create hashed demo accounts:

```
http://127.0.0.1:5000/seed
```

---

## 🔑 Demo Accounts

| Role     | Email                 | Password   |
|----------|-----------------------|------------|
| Admin    | admin@shop.com        | admin123   |
| Customer | jane@example.com      | test123    |
| Customer | john@example.com      | test123    |

---

## 🌐 Pages & URLs

### Customer
| URL               | Page                        |
|-------------------|-----------------------------|
| `/`               | Home (featured products)    |
| `/products`       | Browse + search + filter    |
| `/product/<id>`   | Product detail              |
| `/register`       | Create account              |
| `/login`          | Login                       |
| `/cart`           | Shopping cart               |
| `/checkout`       | Place order                 |
| `/orders`         | Order history               |
| `/orders/<id>`    | Single order detail         |

### Admin (login as admin first)
| URL                        | Page                   |
|----------------------------|------------------------|
| `/admin`                   | Dashboard + analytics  |
| `/admin/products`          | Product list           |
| `/admin/products/add`      | Add new product        |
| `/admin/products/edit/<id>`| Edit product           |
| `/admin/users`             | All users              |
| `/admin/orders`            | All orders             |
| `/admin/orders/<id>`       | Order detail + status  |

---

## 🔒 Security Features

- **bcrypt** password hashing (cost factor 12)
- **Parameterized SQL queries** — no SQL injection possible
- **Session-based auth** with role checks (`@login_required`, `@admin_required`)
- Admin routes are fully protected — customers cannot access them

---

## 🗄️ Database Schema

```
users          → id, name, email, password (bcrypt), role, created_at
products       → id, name, description, price, stock, category, image_url
cart           → id, user_id → users, product_id → products, quantity
orders         → id, user_id → users, total_amount, status, shipping_*, created_at
order_items    → id, order_id → orders, product_id → products, quantity, unit_price
```

---

## 🛠️ Customisation Tips

- **Change accent colour**: Edit `--accent: #e8622a;` in `style.css`
- **Add payment**: Replace the checkout form POST handler in `app.py` with Stripe/PayPal SDK calls
- **Upload product images**: Add `Flask-Uploads` and replace `image_url` with a file upload field
- **Email confirmations**: Add `Flask-Mail` and call it after order creation in `/checkout`

---

## 🐛 Troubleshooting

| Problem | Fix |
|---------|-----|
| `ModuleNotFoundError: flask` | Run `pip install -r requirements.txt` inside your venv |
| `mysql.connector.errors.DatabaseError` | Check DB_CONFIG credentials in `app.py` |
| Blank page / 500 error | Run with `debug=True` (already set) and check terminal |
| `/seed` page shows error | Make sure schema.sql was imported first |
| Images not loading | The app uses Unsplash URLs — requires internet connection |
