# 🎨 Artify — The Art Gallery

A full-stack digital art marketplace built with **ASP.NET Core 8**, **PostgreSQL**, **Redis**, **RabbitMQ**, **Elasticsearch**, and **Cloudinary**. The platform supports three roles: **Admin**, **Artist**, and **Buyer**.

---

## 📁 Solution Structure

```
Artify-The-Art-Gallery/
├── Artify - The Art Gallery.sln   # Visual Studio Solution
├── seed_admin_sample_data.sql     # PostgreSQL seed script
├── API/                           # ASP.NET Core Web API (Backend)
│   ├── Controllers/               # 21 API Controllers
│   ├── Templates/                 # Email HTML templates
│   ├── Program.cs                 # API startup & middleware
│   └── appsettings.json           # API configuration (see below)
├── MVC/                           # ASP.NET Core MVC (Frontend)
│   ├── Controllers/               # 8 MVC Controllers
│   ├── Views/                     # Razor Views (Admin/Artist/Auth/Buyer/Cart/Home/Payment/Wishlist)
│   ├── wwwroot/                   # Static assets (CSS, JS, images)
│   └── Program.cs                 # MVC startup & middleware
├── Repository/                    # Shared Class Library
│   ├── Models/                    # 49 model/DTO files
│   ├── Interfaces/                # 16 interface definitions
│   ├── Implementations/           # 16 repository implementations
│   └── Services/                  # 7 services (Email, Redis, RabbitMQ, Elastic, PayPal, Invoice, Artwork)
└── Python/                        # Python utilities (Demo.py)
```

---

## ⚙️ Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| .NET SDK | 8.0 | Runtime for API & MVC |
| PostgreSQL | 14+ | Primary database |
| Redis | 7+ | Session cache & notifications |
| RabbitMQ | 3.12+ | Async notification messaging |
| Elasticsearch | 8.x | Artwork full-text search |
| Cloudinary | Account | Image/file storage |
| PayPal Developer | Account | Payment gateway |
| Google Cloud | OAuth credentials | Google Login |

---

## 🚀 Quick Start

### 1. Clone & Open Solution

```bash
git clone <repo-url>
cd Artify-The-Art-Gallery
# Open: "Artify - The Art Gallery.sln" in Visual Studio 2022+
```

### 2. Configure appsettings.json

Create `appsettings.json` in **both** `API/` and `MVC/` folders with the following structure.

#### `API/appsettings.json`

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "pgconn": "Host=localhost;Port=5432;Database=artify_db;Username=postgres;Password=YOUR_POSTGRES_PASSWORD",
    "Redis": "localhost:6379"
  },
  "Jwt": {
    "Key": "YOUR_SECRET_JWT_KEY_MIN_32_CHARS_LONG",
    "Issuer": "ArtifyAPI",
    "Audience": "ArtifyMVC"
  },
  "RabbitMQ": {
    "Host": "localhost",
    "Port": 5672,
    "Username": "guest",
    "Password": "guest",
    "VirtualHost": "/",
    "UseSsl": false
  },
  "Cloudinary": {
    "CloudName": "YOUR_CLOUD_NAME",
    "ApiKey": "YOUR_API_KEY",
    "ApiSecret": "YOUR_API_SECRET"
  },
  "PayPal": {
    "ClientId": "YOUR_PAYPAL_CLIENT_ID",
    "ClientSecret": "YOUR_PAYPAL_CLIENT_SECRET",
    "Mode": "sandbox"
  },
  "Elasticsearch": {
    "Uri": "http://localhost:9200",
    "Username": "elastic",
    "Password": "YOUR_ELASTIC_PASSWORD"
  },
  "Email": {
    "Host": "smtp.gmail.com",
    "Port": 587,
    "Username": "your-email@gmail.com",
    "Password": "YOUR_APP_PASSWORD",
    "FromName": "Artify",
    "FromAddress": "your-email@gmail.com"
  }
}
```

#### `MVC/appsettings.json`

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "pgconn": "Host=localhost;Port=5432;Database=artify_db;Username=postgres;Password=YOUR_POSTGRES_PASSWORD"
  },
  "Authentication": {
    "Google": {
      "ClientId": "YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com",
      "ClientSecret": "YOUR_GOOGLE_CLIENT_SECRET"
    }
  },
  "ApiBaseUrl": "http://localhost:5253"
}
```

> ⚠️ **Never commit `appsettings.json` with real credentials to version control.** Use `appsettings.Development.json` or environment variables in production.

---

## 🗄️ Database Schema (PostgreSQL)

Database name: `artify_db`

### Create Database

```sql
CREATE DATABASE artify_db;
```

### Tables

#### `t_user` — Buyer/General Users

```sql
CREATE TABLE t_user (
    c_user_id        SERIAL PRIMARY KEY,
    c_email          VARCHAR(255) UNIQUE NOT NULL,
    c_password_hash  TEXT,
    c_full_name      VARCHAR(255),
    c_username       VARCHAR(100) UNIQUE,
    c_gender         VARCHAR(20),
    c_mobile         VARCHAR(20),
    c_profile_image  TEXT,
    c_created_at     TIMESTAMP DEFAULT NOW()
);
```

#### `t_artist_profile` — Artist Profiles

```sql
CREATE TABLE t_artist_profile (
    c_artist_id       INT PRIMARY KEY REFERENCES t_user(c_user_id),
    c_artist_name     VARCHAR(255),
    c_artist_email    VARCHAR(255) UNIQUE NOT NULL,
    c_password        TEXT,
    c_biography       TEXT,
    c_cover_image     TEXT,
    c_rating_avg      NUMERIC(3,2) DEFAULT 0,
    c_is_verified     BOOLEAN DEFAULT FALSE,
    c_url             TEXT[],
    c_rejected_count  INT DEFAULT 0,
    c_created_at      TIMESTAMP DEFAULT NOW()
);
```

#### `t_category` — Artwork Categories

```sql
CREATE TABLE t_category (
    c_category_id          SERIAL PRIMARY KEY,
    c_category_name        VARCHAR(100) UNIQUE NOT NULL,
    c_category_description TEXT,
    c_is_active            BOOLEAN DEFAULT TRUE,
    c_created_at           TIMESTAMP DEFAULT NOW()
);
```

#### `t_artwork` — Artworks

```sql
CREATE TABLE t_artwork (
    c_artwork_id      SERIAL PRIMARY KEY,
    c_artist_id       INT REFERENCES t_artist_profile(c_artist_id),
    c_category_id     INT REFERENCES t_category(c_category_id),
    c_title           VARCHAR(255) NOT NULL,
    c_description     TEXT,
    c_price           NUMERIC(12,2) NOT NULL,
    c_preview_path    TEXT,
    c_original_path   TEXT,
    c_approval_status VARCHAR(50) DEFAULT 'Pending',  -- Pending | Approved | Rejected
    c_admin_note      TEXT,
    c_likes_count     INT DEFAULT 0,
    c_sell_count      INT DEFAULT 0,
    c_created_at      TIMESTAMP DEFAULT NOW()
);
```

#### `t_order` — Orders

```sql
CREATE TABLE t_order (
    c_order_id      SERIAL PRIMARY KEY,
    c_buyer_id      INT REFERENCES t_user(c_user_id),
    c_total_amount  NUMERIC(12,2),
    c_order_status  VARCHAR(50) DEFAULT 'Pending',  -- Pending | Completed | Cancelled
    c_created_at    TIMESTAMP DEFAULT NOW()
);
```

#### `t_order_item` — Order Line Items

```sql
CREATE TABLE t_order_item (
    c_order_item_id      SERIAL PRIMARY KEY,
    c_order_id           INT REFERENCES t_order(c_order_id),
    c_artwork_id         INT REFERENCES t_artwork(c_artwork_id),
    c_price_at_purchase  NUMERIC(12,2),
    c_created_at         TIMESTAMP DEFAULT NOW()
);
```

#### `t_payment` — Payments

```sql
CREATE TABLE t_payment (
    c_payment_id             SERIAL PRIMARY KEY,
    c_order_id               INT REFERENCES t_order(c_order_id),
    c_transaction_id         VARCHAR(255),
    c_method                 VARCHAR(50),   -- Card | PayPal | etc.
    c_amount_paid            NUMERIC(12,2),
    c_commission_deducted    NUMERIC(12,2),
    c_artist_payout_amount   NUMERIC(12,2),
    c_payment_status         VARCHAR(50),   -- Paid | Failed | Pending
    c_currency               VARCHAR(10) DEFAULT 'USD',
    c_created_at             TIMESTAMP DEFAULT NOW()
);
```

#### `t_wishlist` — User Wishlists

```sql
CREATE TABLE t_wishlist (
    c_wishlist_id  SERIAL PRIMARY KEY,
    c_user_id      INT REFERENCES t_user(c_user_id),
    c_artwork_id   INT REFERENCES t_artwork(c_artwork_id),
    c_added_at     TIMESTAMP DEFAULT NOW(),
    UNIQUE (c_user_id, c_artwork_id)
);
```

#### `t_payout` — Artist Payouts

```sql
CREATE TABLE t_payout (
    c_payout_id      SERIAL PRIMARY KEY,
    c_artist_id      INT REFERENCES t_artist_profile(c_artist_id),
    c_amount         NUMERIC(12,2),
    c_payout_status  VARCHAR(50) DEFAULT 'Pending',  -- Pending | Approved | Rejected
    c_requested_at   TIMESTAMP DEFAULT NOW(),
    c_processed_at   TIMESTAMP,
    c_admin_note     TEXT
);
```

#### `t_admin` — Admin Users

```sql
CREATE TABLE t_admin (
    c_admin_id      SERIAL PRIMARY KEY,
    c_email         VARCHAR(255) UNIQUE NOT NULL,
    c_password_hash TEXT NOT NULL,
    c_full_name     VARCHAR(255),
    c_created_at    TIMESTAMP DEFAULT NOW()
);
```

### Seed Sample Data

Run the provided seed script after creating tables:

```bash
psql -U postgres -d artify_db -f seed_admin_sample_data.sql
```

### Seed Admin User (Manual)

```sql
INSERT INTO t_admin (c_email, c_password_hash, c_full_name)
VALUES ('admin@artify.com', '<bcrypt_hashed_password>', 'Super Admin');
```

> Use BCrypt to hash the password before inserting. The app uses `BCrypt.Net-Next` v4.1.0.

---

## 📦 NuGet Packages

### Repository (Shared Library)

| Package | Version | Purpose |
|---------|---------|---------|
| `BCrypt.Net-Next` | 4.1.0 | Password hashing |
| `Elastic.Clients.Elasticsearch` | 9.3.4 | Elasticsearch client |
| `Mailkit` | 4.15.1 | SMTP email sending |
| `Microsoft.AspNetCore.Authentication.Google` | 8.0.0 | Google OAuth login |
| `Microsoft.AspNetCore.Authentication.JwtBearer` | 8.* | JWT authentication |
| `Microsoft.AspNetCore.Http` | 2.3.9 | HTTP abstractions |
| `Microsoft.Extensions.Caching.StackExchangeRedis` | 10.0.5 | Redis distributed cache |
| `Microsoft.Extensions.Configuration` | 10.0.5 | Configuration |
| `Microsoft.Extensions.Configuration.Binder` | 10.0.5 | Config binding |
| `Npgsql` | 10.0.2 | PostgreSQL ADO.NET driver |
| `RabbitMQ.Client` | 7.2.1 | RabbitMQ messaging |
| `StackExchange.Redis` | 2.12.8 | Redis client |

### API Project

| Package | Version | Purpose |
|---------|---------|---------|
| `CloudinaryDotNet` | 1.28.0 | Image/file cloud storage |
| `Microsoft.AspNetCore.OpenApi` | 8.0.11 | OpenAPI spec generation |
| `Swashbuckle.AspNetCore` | 6.6.2 | Swagger UI |
| `Microsoft.AspNetCore.Authentication.JwtBearer` | 8.0.11 | JWT bearer tokens |
| `Npgsql` | 10.0.2 | PostgreSQL driver |

### MVC Project

| Package | Version | Purpose |
|---------|---------|---------|
| `Dapper` | 2.1.72 | Micro-ORM for SQL queries |
| `CloudinaryDotNet` | 1.28.0 | Image/file upload |

---

## 🔑 Credentials & Secrets Reference

### JWT Settings

| Key | Description |
|-----|-------------|
| `Jwt:Key` | Secret key (min 32 chars, keep private) |
| `Jwt:Issuer` | Token issuer (`ArtifyAPI`) |
| `Jwt:Audience` | Token audience (`ArtifyMVC`) |

- Token is stored in HttpOnly cookie named `ArtistToken`
- Cookie expires in 7 days with sliding expiration
- Session timeout: 30 minutes

### Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project → Enable **Google Identity API**
3. Create **OAuth 2.0 Client ID** (Web Application)
4. Add Authorized Redirect URIs:
   - `http://localhost:5092/signin-google`
   - `https://localhost:5092/signin-google`
5. Copy **Client ID** and **Client Secret** into `MVC/appsettings.json`

### Cloudinary Setup

1. Sign up at [cloudinary.com](https://cloudinary.com)
2. Go to Dashboard → copy **Cloud Name**, **API Key**, **API Secret**
3. Add to `API/appsettings.json` under `Cloudinary`

### PayPal Setup

1. Go to [developer.paypal.com](https://developer.paypal.com)
2. Create a Sandbox App → copy **Client ID** and **Secret**
3. Set `"Mode": "sandbox"` for development, `"Mode": "live"` for production

### Email (Gmail SMTP)

1. Enable 2FA on your Gmail account
2. Generate an **App Password**: Google Account → Security → App Passwords
3. Use that 16-character password as `Email:Password` in `appsettings.json`
4. Port: `587` (TLS), Host: `smtp.gmail.com`

### Redis

- Default local connection: `localhost:6379`
- No authentication required for local development
- Used for: session storage, notification caching (prefix: `Session_`)

### RabbitMQ Queues

| Queue Name | Purpose |
|-----------|---------|
| `artist_notifications` | Artwork approval/rejection, sales, likes |
| `admin_notifications` | New registrations, payments received |
| `buyer_notifications` | Payment confirmations, order updates |

Default local credentials: `guest` / `guest` on port `5672`

### Elasticsearch

- Default URI: `http://localhost:9200`
- Index: `artworks` (auto-created on API startup via `EnsureArtworkIndexAsync()`)
- Used for full-text artwork search

---

## 🌐 Application URLs (Development)

| Service | URL | Description |
|---------|-----|-------------|
| MVC Frontend | `http://localhost:5092` | Main website |
| API Backend | `http://localhost:5253` | REST API |
| Swagger UI | `http://localhost:5253/swagger` | API documentation |
| RabbitMQ UI | `http://localhost:15672` | Queue management |
| Elasticsearch | `http://localhost:9200` | Search engine |

---

## 🛡️ CORS Policy

The API allows credentials from the following origins:

```
http://localhost:5092
https://localhost:5092
http://localhost:5174
https://localhost:5174
```

> If the MVC runs on a different port, update `WithOrigins(...)` in `API/Program.cs`.

---

## 👤 User Roles & Access

| Role | Login Path | Description |
|------|-----------|-------------|
| Admin | `/Auth/AdminLogin` | Full platform management |
| Artist | `/Artist/Login` | Upload & manage artworks, view earnings |
| Buyer | `/Auth/UserLogin` or Google OAuth | Browse, wishlist, purchase artworks |

### Default Landing Page

`/Home/Landingpage` — Public landing page (no auth required)

---

## 🧩 Services Overview

| Service | File | Purpose |
|---------|------|---------|
| `EmailService` | `Repository/Services/EmailService.cs` | MailKit SMTP email sending |
| `RedisService` | `Repository/Services/RedisServices.cs` | Notification storage/retrieval |
| `RabbitService` | `Repository/Services/RabbitService.cs` | Async pub/sub notifications |
| `ElasticService` | `Repository/Services/ElasticService.cs` | Artwork index management |
| `PaypalService` | `Repository/Services/PaypalService.cs` | PayPal REST API integration |
| `InvoiceService` | `Repository/Services/InvoiceService.cs` | PDF invoice generation |
| `AdminArtworkService` | `Repository/Services/AdminArtworkService.cs` | Artwork moderation logic |

---

## 🖥️ API Controllers Reference

| Controller | Route Prefix | Responsibility |
|-----------|-------------|---------------|
| `AuthApiController` | `/api/auth` | Register, Login, JWT, Forgot Password |
| `ArtistApiController` | `/api/artist` | Artist dashboard, profile, earnings |
| `AdminApiController` | `/api/admin` | Admin dashboard, analytics |
| `AdminCategoryApiController` | `/api/admin/category` | Category CRUD |
| `AdminArtistController` | `/api/admin/artist` | Artist management |
| `AdminArtworkModerationApiController` | `/api/admin/artwork` | Approve/Reject artworks |
| `AdminUserController` | `/api/admin/user` | User management |
| `AdminOrderController` | `/api/admin/order` | Order management |
| `AdminPayoutController` | `/api/admin/payout` | Payout approval |
| `AdminAnalyticsController` | `/api/admin/analytics` | Revenue & stats |
| `BuyerApiController` | `/api/buyer` | Buyer profile |
| `BuyerUiArtworkApiController` | `/api/buyer/artwork` | Browse artworks |
| `BuyerOrderApiController` | `/api/buyer/order` | Order history |
| `CartApiController` | `/api/cart` | Cart sync |
| `WishlistApiController` | `/api/wishlist` | Wishlist management |
| `OrderApiController` | `/api/order` | Order placement |
| `PaymentApiController` | `/api/payment` | PayPal payment flow |
| `DownloadApiController` | `/api/download` | Artwork download (post-purchase) |
| `ImageApiController` | `/api/image` | Cloudinary image upload |
| `UserProfileController` | `/api/profile` | User profile update |
| `ElasticTestController` | `/api/elastic` | Search testing |

---

## 🏃 Running the Application

### Option 1: Visual Studio

1. Open `Artify - The Art Gallery.sln`
2. Right-click Solution → **Set Startup Projects**
3. Select **Multiple startup projects**
4. Set both `API` and `MVC` to **Start**
5. Press **F5**

### Option 2: CLI

```bash
# Terminal 1 — API
cd API
dotnet run

# Terminal 2 — MVC
cd MVC
dotnet run
```

### Option 3: dotnet watch (hot reload)

```bash
cd API && dotnet watch run
cd MVC && dotnet watch run
```

---

## 🔧 Infrastructure Setup (Local)

### PostgreSQL

```bash
# Windows — start service
net start postgresql-x64-14

# Create DB
psql -U postgres -c "CREATE DATABASE artify_db;"

# Run schema & seed
psql -U postgres -d artify_db -f seed_admin_sample_data.sql
```

### Redis (Windows via WSL or Memurai)

```bash
# WSL
sudo service redis-server start

# Or use Memurai for Windows
memurai.exe
```

### RabbitMQ

```bash
# Enable management plugin
rabbitmq-plugins enable rabbitmq_management

# Start service (Windows)
net start RabbitMQ

# Admin UI: http://localhost:15672 (guest/guest)
```

### Elasticsearch

```bash
# Start Elasticsearch
bin\elasticsearch.bat   # Windows

# Verify
curl http://localhost:9200
```

---

## 🔒 Security Notes

- All passwords stored using **BCrypt** (`BCrypt.Net-Next`)
- JWT tokens stored in **HttpOnly** cookies (not localStorage)
- Artwork originals are protected — only downloadable after verified purchase (`DownloadApiController`)
- Right-click / DevTools protection via `content-protection.js` injected on all HTML responses
- CSRF protection via ASP.NET Core Antiforgery tokens

---

## 📊 Commission & Payout Logic

- Platform commission: **10%** of each sale
- Artist receives: **90%** of sale price
- Payout requests submitted by artist, approved by admin
- Fields tracked in `t_payment`: `c_commission_deducted`, `c_artist_payout_amount`

---

## 📌 .gitignore Notes

The following are excluded from version control:

```
appsettings.json          # Contains all secrets
bin/, obj/                # Build outputs
*.user                    # VS user settings
.vs/                      # VS workspace settings
```

> Always use `appsettings.Development.json` or environment variables for local overrides.

---

## 👨‍💻 Tech Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | ASP.NET Core MVC 8, Razor Views, Bootstrap 5, Vanilla JS |
| Backend | ASP.NET Core Web API 8 |
| Database | PostgreSQL 14+ (raw SQL via Npgsql + Dapper) |
| Auth | JWT Bearer Tokens + Cookie Auth + Google OAuth 2.0 |
| Cache / Session | Redis (StackExchange.Redis) |
| Message Queue | RabbitMQ (RabbitMQ.Client 7.x) |
| Search | Elasticsearch 8.x (Elastic.Clients.Elasticsearch) |
| File Storage | Cloudinary |
| Email | MailKit (SMTP) |
| Payments | PayPal REST SDK |
| Architecture | Repository Pattern + Interface-based DI |
