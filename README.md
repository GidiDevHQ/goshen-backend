# Goshen Accessories

E-commerce store for a premium watch retailer in Lagos. Two separate projects:

- **Backend:** Django + Django REST Framework (Railway)
- **Frontend:** Next.js App Router + TypeScript + Tailwind + Zustand (Vercel)

```
goshen-accessories/
└── goshen-frontend/      ← separate Next.js project
goshen-backend/           ← this project
```

---

## Brand

| Color | Hex | Use |
|---|---|---|
| Deep maroon | `#7B1C1C` | Primary brand, headers, buttons |
| Dark maroon | `#5E1515` | Hover states, borders, depth |
| Cream | `#F5F0E8` | Page background |
| Warm beige | `#EDE4D3` | Cards, secondary surfaces |
| Espresso | `#3A2E22` | Body text on cream |
| Muted gold | `#C9A646` | Accents, premium highlights |
| White | `#FFFFFF` | Text on maroon, clean cards |

**Fonts:** Playfair Display (headings, product names) + Inter (body, UI)

**Look:** maroon and cream, gold used sparingly, lots of whitespace, large product photography. Boutique feel, not a generic template.

> ⚠️ Hex values were estimated from a receipt image. Confirm against the real logo file with the client before finalising.

---

## Backend (Django/DRF)

### Status
- [x] All endpoints working
- [x] Product serializer: nested `brand`, `category`, `images[]`; write via `brand_id` / `category_id`
- [x] JWT auth (`/auth/login/`, `/auth/register/`)
- [x] All bugs fixed (models, views, authentication)
- [x] Production-ready configuration (gunicorn, whitenoise, PostgreSQL support)
- [ ] Deploy to Railway (see deployment guide below)
- [ ] Enable CORS for the Vercel frontend domain

### Tech Stack
- **Django 6.0.6** with Django REST Framework
- **JWT Authentication** (SimpleJWT) - 1-day access tokens, 7-day refresh tokens
- **SQLite** database (can be switched to PostgreSQL for production)
- **Jazzmin** admin interface
- **CORS** enabled for `localhost:3000`
- **Timezone:** Africa/Lagos

### Data Models
1. **Brand** - Watch brands with logos and descriptions
2. **Category** - Product categories
3. **Product** - Products with pricing, discounts, featured flag, stock status
4. **ProductImage** - Multiple images per product with primary image flag
5. **PromoCode** - Discount codes with expiry dates
6. **Customer** - User profile extension with phone and address
7. **Order** - Orders with status tracking (pending → confirmed → shipped → delivered/cancelled)
8. **OrderItem** - Individual items in orders with quantities and prices
9. **Notification** - Order-related notifications

### API Endpoints
- `POST /api/auth/register/` - User registration
- `POST /api/auth/login/` - User login
- `POST /api/refresh/` - JWT token refresh
- `GET /api/brands/` - List all brands
- `GET /api/categories/` - List all categories
- `GET /api/products/` - List products (supports filtering by brand, category, stock)
- `GET /api/products/featured/` - Get featured products
- `GET /api/products/{id}/` - Get product details
- `POST /api/promocodes/validate/` - Validate promo code
- `GET /api/customers/` - Customer profiles (authenticated)
- `GET /api/orders/` - Order management (authenticated)
- `GET /api/orders/my_orders/` - Get current user's orders
- `GET /api/notifications/` - Order notifications (authenticated)

### Permissions
- Public read access for brands, categories, and products
- Authenticated users can manage their own orders and profiles
- Admin users have full CRUD access via `/admin/`

---

## Setup & Installation

### 1. Clone and Navigate
```bash
cd goshen-backend
```

### 2. Create Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Environment Variables
Create a `.env` file in the project root:
```env
# Django Settings
SECRET_KEY=your-secret-key-here
DEBUG=True

# Database Settings (SQLite - default)
DB_NAME=goshen_db
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_PORT=
```

**Generate a secure SECRET_KEY:**
```bash
python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
```

### 5. Run Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Create Superuser (Optional)
```bash
python manage.py createsuperuser
```

### 7. Run Development Server
```bash
python manage.py runserver
# Or on a different port
python manage.py runserver 8080
```

The API will be available at:
- **API:** http://localhost:8000/api/
- **Admin:** http://localhost:8000/admin/

---

## Project Structure

```
goshen-backend/
├── goshen/                 # Main project settings
│   ├── settings.py        # Django configuration
│   ├── urls.py            # Root URL routing
│   └── wsgi.py
├── store/                 # Main app
│   ├── models.py          # Database models
│   ├── views.py           # API views
│   ├── serializers.py     # DRF serializers
│   ├── urls.py            # App URL routing
│   └── admin.py           # Admin configuration
├── venv/                  # Virtual environment
├── .env                   # Environment variables (not in git)
├── manage.py              # Django management script
├── requirements.txt       # Python dependencies
└── README.md
```

---

## Frontend Integration Notes

- Money fields come from Django as **strings** (`price: "45000.00"`), so use `Number()` / `parseFloat()` before doing maths.
- All product images are served from the Django media folder
- CORS is configured for `localhost:3000` (update for production Vercel domain)
- JWT tokens should be stored in frontend and included in Authorization header: `Bearer <token>`

---

## 🚀 Deployment to Railway

### Prerequisites
- GitHub account
- Railway account ([sign up at railway.app](https://railway.app))
- Code pushed to GitHub repository

### Step 1: Create New Project on Railway

1. Go to [railway.app](https://railway.app) and sign in
2. Click **"New Project"**
3. Select **"Deploy from GitHub repo"**
4. Choose your `goshen-backend` repository
5. Railway will automatically detect it's a Python project

### Step 2: Add PostgreSQL Database

1. In your Railway project, click **"New"** → **"Database"** → **"Add PostgreSQL"**
2. Railway will automatically:
   - Create a PostgreSQL database
   - Generate a `DATABASE_URL` environment variable
   - Connect it to your Django app

### Step 3: Set Environment Variables

In your Railway project settings, go to **"Variables"** tab and add:

```env
SECRET_KEY=<generate-new-secret-key>
DEBUG=False
CORS_ALLOWED_ORIGINS=https://your-frontend-domain.vercel.app,http://localhost:3000
```

**Generate a new SECRET_KEY:**
```bash
python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
```

> ⚠️ **Important:** Railway automatically provides `DATABASE_URL` and `RAILWAY_PUBLIC_DOMAIN` - don't add these manually!

### Step 4: Deploy

1. Railway will automatically deploy when you push to GitHub
2. First deployment takes 2-5 minutes
3. Watch the deployment logs in Railway dashboard
4. Once complete, you'll get a public URL like: `https://goshen-backend-production.up.railway.app`

### Step 5: Create Superuser (via Railway CLI)

Install Railway CLI:
```bash
npm i -g @railway/cli
```

Login and run commands:
```bash
railway login
railway link  # Select your project
railway run python manage.py createsuperuser
```

Or use the Railway dashboard **"Shell"** tab to run:
```bash
python manage.py createsuperuser
```

### Step 6: Test Your API

Your API will be available at:
- **API Base:** `https://your-app.railway.app/api/`
- **Admin Panel:** `https://your-app.railway.app/admin/`
- **Example:** `https://your-app.railway.app/api/products/`

Test endpoints:
```bash
# Get all products
curl https://your-app.railway.app/api/products/

# Get featured products
curl https://your-app.railway.app/api/products/featured/
```

### Step 7: Update Frontend

Once deployed, update your frontend's `.env.local`:
```env
NEXT_PUBLIC_API_URL=https://your-app.railway.app/api
```

And update Railway's `CORS_ALLOWED_ORIGINS` to include your Vercel domain:
```env
CORS_ALLOWED_ORIGINS=https://your-frontend.vercel.app,http://localhost:3000
```

---

## Deployment Troubleshooting

### Build fails with "Module not found"
- Check that all dependencies are in `requirements.txt`
- Railway uses the exact versions specified

### Database connection errors
- Verify PostgreSQL plugin is added to your project
- `DATABASE_URL` should be automatically set by Railway
- Check logs: **Settings** → **Logs**

### Static files not loading
- Ensure `python manage.py collectstatic` runs in build (defined in `railway.json`)
- Whitenoise should serve static files automatically

### CORS errors from frontend
- Add your Vercel domain to `CORS_ALLOWED_ORIGINS` in Railway variables
- Format: `https://your-app.vercel.app` (no trailing slash)

### Check deployment logs
```bash
railway logs
```

---

## Post-Deployment Checklist

- [ ] API endpoints responding correctly
- [ ] Admin panel accessible
- [ ] PostgreSQL database connected
- [ ] Static files loading (admin CSS works)
- [ ] CORS configured for frontend domain
- [ ] Superuser account created
- [ ] Test authentication (login/register)
- [ ] Environment variables secured (DEBUG=False)
- [ ] Frontend connected to production API

---

## Notes

- **Fixed bugs:** Model field types, authentication logic, password validation, whitespace issues
- **Security:** Never commit `.env` file (already in `.gitignore`)
- **Production:** Generate a new SECRET_KEY for Railway deployment
- **Automatic deployments:** Railway redeploys automatically on git push
- **Database backups:** Railway Pro plan includes automatic PostgreSQL backups

---

## License

Proprietary - Goshen Accessories
