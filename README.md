# 📱 E-Commerce Phone Store - Monorepo Project

> 🔤 **Ngôn ngữ mặc định: tiếng Việt** cho tài liệu, PR/Issue và bình luận review.

Dự án monorepo bao gồm backend API (Express.js + TypeScript), 2 frontend apps (Next.js), và blockchain payment integration (Hardhat) cho hệ thống bán điện thoại và sản phẩm Apple.

## 📋 Mục Lục

- [Tổng Quan](#tổng-quan)
- [Tech Stack](#tech-stack)
- [Cấu Trúc Dự Án](#cấu-trúc-dự-án)
- [Hướng Dẫn Cài Đặt](#hướng-dẫn-cài-đặt)
- [Chạy Ứng Dụng](#chạy-ứng-dụng)
- [Blockchain Payment](#blockchain-payment)
- [Biến Môi Trường](#biến-môi-trường)
- [API Documentation](#api-documentation)
- [Đóng Góp](#đóng-góp)
- [Troubleshooting](#troubleshooting)

> **📚 Tài liệu chi tiết**: Xem [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md) để có hướng dẫn đầy đủ về kiến trúc, luồng hoạt động, database schema, và blockchain integration.

## 🎯 Tổng Quan

Dự án này là một hệ thống e-commerce hoàn chỉnh bán sản phẩm Apple (điện thoại, tablet, laptop, đồng hồ, phụ kiện) với:

- **Backend API** (`backend/`): RESTful API với authentication, RBAC, session management, và xử lý thanh toán
- **Customer Frontend** (`phone-app/`): Trang web khách hàng với Next.js 15 App Router
- **Admin Dashboard** (`admin-dashboard/`): Bảng điều khiển quản trị với Next.js 14, shadcn/ui và React Query
- **Blockchain Payment** (`blockchain/`): Smart contracts với Hardhat cho thanh toán crypto & NFT receipts
- **Database**: PostgreSQL với Prisma ORM, hỗ trợ category hierarchy linh hoạt

## 🛠 Tech Stack

### Backend (`backend/`)

- **Runtime**: Node.js 20+ + TypeScript 5.x
- **Framework**: Express.js 4.x
- **Database**: PostgreSQL 12+
- **ORM**: Prisma 6.x
- **Authentication**: JWT (Access + Refresh Token)
- **Session**: RefreshSession model với HTTP-only cookies
- **Validation**: Zod schemas
- **Security**: Helmet, CORS, Rate Limiting, bcrypt
- **File Upload**: Multer
- **API Testing**: `.http` files (VS Code REST Client)

### Frontend - Customer App (`phone-app/`)

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript 5.x
- **UI Library**: Radix UI + shadcn/ui
- **Styling**: Tailwind CSS 4.x
- **Icons**: Lucide React
- **Forms**: React Hook Form + Zod
- **Theme**: next-themes (dark/light mode)
- **State Management**: React Query (@tanstack/react-query 5.x)
- **API Client**: Axios với auto-refresh
- **Blockchain**: ethers.js 5.7 cho MetaMask integration

### Frontend - Admin Dashboard (`admin-dashboard/`)

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript 5.x
- **UI Components**: shadcn/ui + Radix UI
- **Styling**: Tailwind CSS 3.x
- **State Management**: Zustand 4.x
- **Server State**: React Query (@tanstack/react-query 5.x)
- **Forms**: React Hook Form + Zod
- **API Client**: Axios với JWT interceptor
- **Charts**: Recharts 2.x
- **Notifications**: Sonner
- **Icons**: Lucide React

### Blockchain (`blockchain/`)

- **Framework**: Hardhat 2.19
- **Language**: Solidity + TypeScript
- **Smart Contracts**: NFTReceipt.sol (ERC-721)
- **Dependencies**: OpenZeppelin Contracts 4.9
- **Network**: BSC Testnet/Mainnet support
- **Tools**: ethers.js 6.14, hardhat-ethers

### DevOps & Tools

- **Containerization**: Docker & Docker Compose
- **Package Manager**: npm
- **Version Control**: Git
- **Development**: Nodemon, ts-node, tsx
- **Testing**: Hardhat Test (cho smart contracts)

## 📁 Cấu Trúc Dự Án

```
d:\Work\newpro/
├── backend/                          # Backend API (Express + TypeScript)
│   ├── src/
│   │   ├── app.ts                   # Express app setup với middlewares
│   │   ├── index.ts                 # Server entry point
│   │   ├── controllers/             # Request handlers (auth, product, order, cart, etc.)
│   │   ├── services/                # Business logic layer
│   │   ├── routes/                  # API routes
│   │   │   ├── auth.route.ts       # /api/auth/*
│   │   │   ├── product.route.ts    # /api/products/*
│   │   │   ├── category.route.ts   # /api/categories/*
│   │   │   ├── order.route.ts      # /api/orders/*
│   │   │   ├── cart.route.ts       # /api/cart/*
│   │   │   ├── admin.route.ts      # /api/admin/*
│   │   │   ├── dashboard.route.ts  # /api/dashboard/*
│   │   │   └── upload.route.ts     # /api/upload/*
│   │   ├── schemas/                 # Zod validation schemas
│   │   ├── middlewares/             # auth, error handling, validation
│   │   └── utils/                   # jwt, env, prisma client, cookies
│   ├── prisma/
│   │   ├── schema.prisma           # Database schema với Category hierarchy
│   │   ├── seed.ts                 # Seed data
│   │   └── migrations/             # Database migrations
│   ├── scripts/
│   │   ├── create-admin.ts         # Script tạo admin user
│   │   └── fix-admin-role.ts       # Script fix admin role
│   ├── public/pictures/            # Product images (static files)
│   ├── uploads/                    # User uploaded files
│   ├── package.json
│   ├── tsconfig.json
│   ├── docker-compose.yml
│   └── *.http                      # API testing files
│
├── phone-app/                        # Customer Frontend (Next.js 15)
│   ├── src/
│   │   ├── app/                    # Next.js App Router
│   │   │   ├── layout.tsx          # Root layout
│   │   │   ├── page.tsx            # Home page
│   │   │   ├── (auth)/             # Auth routes (login, register)
│   │   │   ├── (account)/          # Account routes (profile, orders)
│   │   │   ├── products/           # Product pages
│   │   │   └── checkout/           # Checkout flow
│   │   ├── components/             # Reusable React components
│   │   │   ├── auth-provider.tsx
│   │   │   ├── login-form.tsx
│   │   │   └── ui/                 # shadcn/ui components
│   │   ├── lib/                    # Utilities
│   │   │   ├── api.ts              # API client
│   │   │   ├── auth-client.ts      # Auth utilities
│   │   │   └── token.ts            # Token management
│   │   ├── hooks/                  # Custom React hooks
│   │   └── utils/                  # Helper functions
│   ├── public/pictures/            # Static product images
│   ├── package.json
│   ├── tsconfig.json
│   └── next.config.ts
│
├── admin-dashboard/                  # Admin Dashboard (Next.js 14)
│   ├── src/
│   │   ├── app/
│   │   │   ├── layout.tsx          # Root layout với providers
│   │   │   ├── providers.tsx       # React Query + Toast providers
│   │   │   ├── (auth)/             # Auth routes
│   │   │   │   └── login/
│   │   │   └── (dashboard)/        # Protected admin routes
│   │   │       ├── layout.tsx      # Dashboard layout (sidebar + header)
│   │   │       ├── page.tsx        # Dashboard home
│   │   │       ├── products/       # Product management
│   │   │       ├── orders/         # Order management
│   │   │       ├── customers/      # Customer management
│   │   │       ├── categories/     # Category management
│   │   │       └── promotions/     # Promotion management
│   │   ├── components/
│   │   │   ├── layout/             # sidebar, header
│   │   │   ├── products/           # Product-specific components
│   │   │   ├── dashboard/          # Dashboard widgets
│   │   │   └── ui/                 # shadcn/ui components
│   │   ├── hooks/
│   │   │   ├── use-auth.ts         # React Query auth hook
│   │   │   └── use-categories.ts   # React Query category hook
│   │   ├── lib/
│   │   │   ├── api.ts              # Axios instance với JWT interceptor
│   │   │   └── auth.ts             # Auth utilities
│   │   ├── types/                  # TypeScript types
│   │   └── store/                  # Zustand stores
│   ├── public/pictures/            # Shared product images
│   ├── package.json
│   ├── tsconfig.json
│   ├── tailwind.config.ts
│   └── DESIGN_SYSTEM.md            # Design system documentation
│
├── blockchain/                       # Blockchain Smart Contracts (Hardhat)
│   ├── contracts/
│   │   └── NFTReceipt.sol          # ERC-721 NFT receipt contract
│   ├── scripts/
│   │   └── deploy.ts               # Deployment script
│   ├── deployments/                # Deployed contract addresses
│   ├── config/                     # Network configurations
│   ├── hardhat.config.ts           # Hardhat configuration
│   ├── package.json
│   └── tsconfig.json
│
├── .github/
│   └── copilot-instructions.md     # GitHub Copilot instructions
├── .gitignore
├── GIT_TROUBLESHOOTING.md          # Git troubleshooting guide
├── BACKEND_SUMMARY.md              # Backend documentation
├── ORDER_FLOW_GUIDE.md             # Order flow documentation
├── BLOCKCHAIN_PAYMENT_FLOW.md      # Blockchain payment guide
├── NFT_RECEIPT_USER_GUIDE.md       # NFT receipt user guide
├── NFT_METAMASK_GUIDE.md           # MetaMask integration guide
└── README.md                        # This file
```

## 🚀 Hướng Dẫn Cài Đặt

### Yêu Cầu Tiên Quyết

- Node.js >= 16.x
- npm >= 8.x
- PostgreSQL >= 12.x (for local development)
- Docker & Docker Compose (optional, for containerized setup)

### Clone Repository

```bash
git clone https://github.com/huyshelby/tesst.git
cd newpro
```

### Backend Setup

```bash
cd backend

# Cài dependencies
npm install

# Setup environment variables (tạo file .env)
# Copy từ mẫu bên dưới hoặc xem phần Biến Môi Trường

# Khởi động PostgreSQL (sử dụng Docker - recommended)
docker-compose up -d

# Tạo database và chạy migrations
npx prisma migrate dev

# (Optional) Seed database với sample data
npm run seed

# (Optional) Tạo admin user
npm run create-admin

# Khởi động dev server
npm run dev
# Server chạy tại http://localhost:4000
```

### Frontend Setup

**Phone App (Customer)**:

```bash
cd phone-app

# Cài dependencies
npm install

# Setup environment variables (tạo file .env.local)
# NEXT_PUBLIC_API_BASE_URL=http://localhost:4000/api

# Chạy dev server
npm run dev
# App chạy tại http://localhost:3000
```

**Admin Dashboard**:

```bash
cd admin-dashboard

# Cài dependencies
npm install

# Setup environment variables (tạo file .env.local)
# NEXT_PUBLIC_API_URL=http://localhost:4000/api

# Chạy dev server
npm run dev
# Dashboard chạy tại http://localhost:3001
```

**Blockchain (Optional - cho crypto payment)**:

```bash
cd blockchain

# Cài dependencies
npm install

# Compile smart contracts
npm run compile

# Deploy to local network (cần chạy hardhat node trước)
npm run node              # Terminal 1
npm run deploy:local      # Terminal 2

# Deploy to BSC Testnet (cần config PRIVATE_KEY trong .env)
npm run deploy:testnet
```

## 🎬 Chạy Ứng Dụng

### Development Mode

**Backend** (Terminal 1):

```bash
cd backend
npm run dev
# Server chạy tại http://localhost:4000
# API base: http://localhost:4000/api
```

**Phone App - Customer Frontend** (Terminal 2):

```bash
cd phone-app
npm run dev
# App chạy tại http://localhost:3000
```

**Admin Dashboard** (Terminal 3):

```bash
cd admin-dashboard
npm run dev
# Dashboard chạy tại http://localhost:3001
```

**Blockchain Node** (Terminal 4 - Optional):

```bash
cd blockchain
npm run node
# Local Hardhat network chạy tại http://localhost:8545
```

### Sử Dụng Docker Compose (Backend + Database)

```bash
cd backend
docker-compose up -d
```

Điều này sẽ:

- Khởi động PostgreSQL container trên port 5432
- Database: `mini_db`
- Credentials: `postgres:password`

**Lưu ý**: Docker Compose chỉ setup database, bạn vẫn cần chạy backend và frontend riêng.

### Build & Production

**Backend**:

```bash
cd backend
npm run build      # Compile TypeScript
npm start          # Run production server
```

**Phone App**:

```bash
cd phone-app
npm run build
npm start
```

**Admin Dashboard**:

```bash
cd admin-dashboard
npm run build
npm start
```

## � Blockchain Payment

Dự án hỗ trợ thanh toán crypto qua smart contracts (NFTReceipt) và MetaMask integration.

### Features

- ✅ **Crypto Payment**: Thanh toán bằng BNB/BUSD trên BSC network
- ✅ **NFT Receipt**: Tự động mint NFT receipt sau khi thanh toán thành công
- ✅ **MetaMask Integration**: Kết nối ví và xác nhận giao dịch
- ✅ **Transaction Verification**: Theo dõi trạng thái giao dịch on-chain
- ✅ **Multi-Network Support**: BSC Testnet và Mainnet

### Setup Blockchain

1. **Install Dependencies**:
```bash
cd blockchain
npm install
```

2. **Configure Environment** (`.env`):
```env
PRIVATE_KEY=your_deployer_private_key
BSC_TESTNET_RPC=https://data-seed-prebsc-1-s1.binance.org:8545
BSC_MAINNET_RPC=https://bsc-dataseed.binance.org
BSCSCAN_API_KEY=your_bscscan_api_key
```

3. **Compile Contracts**:
```bash
npm run compile
```

4. **Deploy to Network**:
```bash
# Local development
npm run node              # Start local Hardhat network
npm run deploy:local      # Deploy to local

# BSC Testnet
npm run deploy:testnet

# BSC Mainnet (production)
npm run deploy:mainnet
```

5. **Update Backend với Contract Address**:
Sau khi deploy, copy contract address từ `blockchain/deployments/` và cập nhật backend config.

### User Flow - Crypto Payment

1. **User chọn thanh toán crypto** → Chọn network (BSC) và token (BNB/BUSD)
2. **Connect MetaMask** → User kết nối ví MetaMask
3. **Confirm Transaction** → User xác nhận giao dịch trong MetaMask
4. **Transaction Processing** → Giao dịch được gửi lên blockchain
5. **NFT Receipt Minted** → Smart contract tự động mint NFT receipt cho user
6. **Order Confirmed** → Backend cập nhật order status sau khi verify transaction

### Tài Liệu Blockchain

- [BLOCKCHAIN_PAYMENT_FLOW.md](./BLOCKCHAIN_PAYMENT_FLOW.md) - Chi tiết luồng thanh toán
- [NFT_RECEIPT_USER_GUIDE.md](./NFT_RECEIPT_USER_GUIDE.md) - Hướng dẫn user sử dụng
- [NFT_METAMASK_GUIDE.md](./NFT_METAMASK_GUIDE.md) - Hướng dẫn setup MetaMask
- [BLOCKCHAIN_PAYMENT_TROUBLESHOOTING.md](./BLOCKCHAIN_PAYMENT_TROUBLESHOOTING.md) - Khắc phục sự cố

## 🔐 Biến Môi Trường

### Backend (`backend/.env`)

```env
# Database
DATABASE_URL="postgresql://postgres:password@localhost:5432/mini_db?schema=public"

# JWT Secrets
JWT_SECRET=super-secret-access-32bytes
JWT_REFRESH_SECRET=super-secret-refresh-32bytes

# Session Configuration
REFRESH_TOKEN_DAYS=30
COOKIE_NAME=refresh_token

# Server
PORT=4000
NODE_ENV=development

# Email (cho password reset - optional)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
FROM_EMAIL=noreply@yourapp.com

# Blockchain (optional - nếu dùng crypto payment)
BLOCKCHAIN_RPC_URL=https://data-seed-prebsc-1-s1.binance.org:8545
NFT_CONTRACT_ADDRESS=0x...
PAYMENT_WALLET_ADDRESS=0x...

# CORS (already configured in app.ts)
# Supports: http://localhost:3000 (phone-app) và http://localhost:3001 (admin-dashboard)
```

### Phone App (`phone-app/.env.local`)

```env
# Backend API URL
NEXT_PUBLIC_API_BASE_URL=http://localhost:4000/api

# Blockchain (optional - nếu dùng crypto payment)
NEXT_PUBLIC_BLOCKCHAIN_RPC_URL=https://data-seed-prebsc-1-s1.binance.org:8545
NEXT_PUBLIC_NFT_CONTRACT_ADDRESS=0x...
NEXT_PUBLIC_CHAIN_ID=97  # BSC Testnet = 97, Mainnet = 56
```

### Admin Dashboard (`admin-dashboard/.env.local`)

```env
# Backend API URL
NEXT_PUBLIC_API_URL=http://localhost:4000/api
```

### Blockchain (`blockchain/.env`)

```env
# Deployer private key (DO NOT commit to git!)
PRIVATE_KEY=your_private_key_without_0x

# RPC URLs
BSC_TESTNET_RPC=https://data-seed-prebsc-1-s1.binance.org:8545
BSC_MAINNET_RPC=https://bsc-dataseed.binance.org

# BSCScan API key (for contract verification)
BSCSCAN_API_KEY=your_bscscan_api_key
```

**Lưu ý quan trọng**:

- ⚠️ Backend chạy trên port **4000** (không phải 3001)
- Phone App chạy trên port **3000**
- Admin Dashboard chạy trên port **3001**
- Blockchain node (local) chạy trên port **8545**
- Refresh token được lưu trong HTTP-only cookie
- Access token có thời hạn 15 phút, refresh token 30 ngày
- **KHÔNG commit** private key vào git repository

## 📚 API Documentation
NODE_ENV=development

# CORS (already configured in app.ts)
# Supports: http://localhost:3000 (phone-app) và http://localhost:3001 (admin-dashboard)
```

### Phone App (`phone-app/.env.local`)

```env
# Backend API URL
NEXT_PUBLIC_API_BASE_URL=http://localhost:4000/api

# Blockchain (optional - nếu dùng crypto payment)
NEXT_PUBLIC_BLOCKCHAIN_RPC_URL=https://data-seed-prebsc-1-s1.binance.org:8545
NEXT_PUBLIC_NFT_CONTRACT_ADDRESS=0x...
NEXT_PUBLIC_CHAIN_ID=97  # BSC Testnet = 97, Mainnet = 56
```

### Admin Dashboard (`admin-dashboard/.env.local`)

```env
# Backend API URL
NEXT_PUBLIC_API_URL=http://localhost:4000/api
```

**Lưu ý quan trọng**:

- ⚠️ Backend chạy trên port **4000** (không phải 3001)
- Phone App chạy trên port **3000**
- Admin Dashboard chạy trên port **3001**
- Blockchain node (local) chạy trên port **8545**
- Refresh token được lưu trong HTTP-only cookie
- Access token có thời hạn 15 phút, refresh token 30 ngày
- **KHÔNG commit** private key vào git repository

## 📚 API Documentation

### API Base URL

- **Development**: `http://localhost:4000/api`
- **Health Check**: `http://localhost:4000/health`

### Authentication Routes (`/api/auth`)

- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login (returns access token + refresh token cookie)
- `POST /api/auth/logout` - User logout (clears refresh token)
- `POST /api/auth/refresh` - Refresh access token
- `GET /api/auth/me` - Get current authenticated user

### Password Reset Routes (`/api/password`)

- `POST /api/password/forgot` - Request password reset
- `POST /api/password/reset` - Reset password with token

### Category Routes (`/api/categories`)

- `GET /api/categories` - List all categories (supports hierarchy)
- `GET /api/categories/:id` - Get category by ID
- `POST /api/categories` - Create category (Admin only)
- `PUT /api/categories/:id` - Update category (Admin only)
- `DELETE /api/categories/:id` - Delete category (Admin only)

### Product Routes (`/api/products`)

- `GET /api/products` - List products (with filters, pagination)
- `GET /api/products/:id` - Get product details
- `POST /api/products` - Create product (Admin only)
- `PUT /api/products/:id` - Update product (Admin only)
- `DELETE /api/products/:id` - Delete product (Admin only)

### Cart Routes (`/api/cart`)

- `GET /api/cart` - Get user's cart
- `POST /api/cart/items` - Add item to cart
- `PUT /api/cart/items/:id` - Update cart item
- `DELETE /api/cart/items/:id` - Remove cart item
- `DELETE /api/cart` - Clear cart

### Order Routes (`/api/orders`)

- `GET /api/orders` - List user's orders
- `GET /api/orders/:id` - Get order details
- `POST /api/orders` - Create order
- `PUT /api/orders/:id/status` - Update order status (Admin only)

### Dashboard Routes (`/api/dashboard`) - Admin Only

- `GET /api/dashboard/stats` - Dashboard statistics
- `GET /api/dashboard/revenue` - Revenue analytics
- `GET /api/dashboard/products/top` - Top selling products

### Admin Routes (`/api/admin`) - Admin Only

- `GET /api/admin/users` - List all users
- `PUT /api/admin/users/:id/role` - Update user role
- `DELETE /api/admin/users/:id` - Delete user

### Upload Routes (`/api/upload`)

- `POST /api/upload` - Upload product image (Admin only)

### Static File Serving

- `/pictures/*` - Product images từ `backend/public/pictures/`
- `/uploads/*` - User uploaded files từ `backend/uploads/`

### Testing API

Sử dụng file `.http` trong thư mục `backend/`:

- `test-simple.http` - Basic CRUD operations
- `test-rbac.http` - Role-based access control testing
- `test-category.http` - Category API testing
- `test-order-flow.http` - Order flow testing
- `test-ecommerce.http` - E-commerce flow testing

**Với VS Code REST Client extension**:

1. Cài extension "REST Client"
2. Mở file `.http`
3. Click "Send Request" trên mỗi request

**Hoặc dùng curl**:

```bash
# Login
curl -X POST http://localhost:4000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"admin123"}'

# Get products
curl http://localhost:4000/api/products
```

Chi tiết đầy đủ xem:

- [API-RBAC.md](./backend/API-RBAC.md) - Authentication & Authorization
- [API-CATEGORY.md](./backend/API-CATEGORY.md) - Category API
- [API-ECOMMERCE.md](./backend/API-ECOMMERCE.md) - E-commerce APIs
- [API-PASSWORD-RESET.md](./backend/API-PASSWORD-RESET.md) - Password reset flow
- [ORDER_FLOW_GUIDE.md](./ORDER_FLOW_GUIDE.md) - Order flow documentation
- [BLOCKCHAIN_PAYMENT_FLOW.md](./BLOCKCHAIN_PAYMENT_FLOW.md) - Blockchain payment integration

## 📝 Database Schema

Database sử dụng Prisma ORM với PostgreSQL. Xem đầy đủ trong [prisma/schema.prisma](./backend/prisma/schema.prisma).

### Core Models

#### User

```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  password  String   // bcrypt hashed
  name      String
  role      Role     @default(USER)  // USER | ADMIN
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

#### RefreshSession

```prisma
model RefreshSession {
  id         String    @id @default(uuid())
  userId     String
  expiresAt  DateTime
  revokedAt  DateTime?  // null = active, non-null = revoked
}
```

#### Category (Hierarchical)

```prisma
model Category {
  id          String     @id @default(uuid())
  name        String     @unique
  slug        String     @unique
  description String?
  parentId    String?    // Self-reference for hierarchy
  parent      Category?  @relation("CategoryHierarchy")
  children    Category[] @relation("CategoryHierarchy")
  products    Product[]
  displayOrder Int       @default(0)
  isActive    Boolean    @default(true)
}
```

**Ví dụ hierarchy**: "Điện thoại" → "iPhone" → "iPhone 15 Series"

#### Product

```prisma
model Product {
  id          String   @id @default(uuid())
  name        String
  slug        String   @unique
  description String?
  price       Float
  listPrice   Float?   // Original price (for discount display)
  image       String
  images      String[] // Additional images
  categoryId  String
  category    Category @relation(fields: [categoryId])
  brand       String
  stock       Int      @default(0)
  rating      Float?   @default(0)
  reviews     Int      @default(0)
  badges      String[] // ["Trả góp 0%", "Giảm sốc"]
  installment Boolean  @default(false)
  isActive    Boolean  @default(true)
  ram         Int?
  storage     Int?
  specs       Json?    // Flexible specs object
}
```

#### Cart & CartItem

```prisma
model Cart {
  id        String   @id @default(uuid())
  userId    String?  @unique      // For logged-in users
  sessionId String?  @unique      // For anonymous users
  items     CartItem[]
}

model CartItem {
  id              String  @id @default(uuid())
  cartId          String
  productId       String
  quantity        Int     @default(1)
  selectedColor   String?
  selectedStorage String?
}
```

#### Order & OrderItem

```prisma
model Order {
  id            String        @id @default(uuid())
  userId        String
  orderNumber   String        @unique
  status        OrderStatus   @default(PENDING)
  
  // Customer info
  customerName  String
  customerEmail String
  customerPhone String
  
  // Shipping info
  shippingAddress  String
  shippingCity     String
  shippingDistrict String?
  shippingWard     String?
  
  // Payment
  paymentMethod   PaymentMethod  // COD, CARD, MOMO, VNPAY, etc.
  paymentStatus   PaymentStatus  @default(PENDING)
  
  // Crypto payment (nếu dùng crypto)
  cryptoWallet    String?
  cryptoNetwork   String?
  cryptoToken     String?
  cryptoTxHash    String?
  
  // Pricing
  subtotal      Float
  shippingFee   Float  @default(0)
  discount      Float  @default(0)
  total         Float
  
  items         OrderItem[]
}

enum OrderStatus {
  PENDING
  CONFIRMED
  PROCESSING
  SHIPPING
  DELIVERED
  CANCELLED
}

enum PaymentMethod {
  COD
  CARD
  MOMO
  VNPAY
  BANK_TRANSFER
  INSTALLMENT
  CRYPTO
}
```

### Migrations

```bash
# Tạo migration mới
npx prisma migrate dev --name your_migration_name

# Apply migrations
npx prisma migrate deploy

# Reset database (⚠️ xóa tất cả data)
npx prisma migrate reset

# Seed database
npm run seed
```

## 👥 Đóng Góp

1. **Fork** repository
2. **Tạo branch** cho feature: `git checkout -b feature/your-feature`
3. **Commit** changes: `git commit -m "Add your feature"`
4. **Push** to branch: `git push origin feature/your-feature`
5. **Tạo Pull Request**

### Coding Standards

- Sử dụng TypeScript
- Follow ESLint rules
- Viết comments tiếng Việt cho logic phức tạp
- Tạo commit message rõ ràng

## 🐛 Troubleshooting

### Git Issues

Nếu gặp lỗi liên quan đến Git (submodule, large files, merge conflicts):
→ Xem chi tiết trong [GIT_TROUBLESHOOTING.md](./GIT_TROUBLESHOOTING.md)

### Database Connection Issues

```bash
# Kiểm tra DATABASE_URL trong .env
cat backend/.env | grep DATABASE_URL

# Kiểm tra PostgreSQL service đang chạy
# Windows:
netstat -ano | findstr :5432

# Kiểm tra với Docker
docker ps
docker logs <container_id>

# Nếu dùng Docker Compose
cd backend
docker-compose ps
docker-compose logs postgres

# Reset migrations (⚠️ XÓA TẤT CẢ DATA)
cd backend
npx prisma migrate reset
npm run seed
```

### Port Already in Use

```bash
# Windows
netstat -ano | findstr :4000
taskkill /PID <PID> /F

# Hoặc thay đổi port trong backend/.env
PORT=4001
```

### Node Modules Issues

```bash
# Clear cache và reinstall
npm cache clean --force
rm -rf node_modules package-lock.json
npm install

# Nếu dùng pnpm hoặc yarn
pnpm install --force
# hoặc
yarn install --force
```

### CORS Errors

Nếu frontend không kết nối được backend:

1. **Kiểm tra backend CORS config** trong `backend/src/app.ts`:

```typescript
cors({
  origin: ["http://localhost:3000", "http://localhost:3001"],
  credentials: true,
});
```

2. **Kiểm tra API URL** trong frontend `.env.local`
3. **Đảm bảo backend đang chạy** trên đúng port 4000

### Prisma Issues

```bash
# Regenerate Prisma Client
npx prisma generate

# Xem database trong Prisma Studio
npx prisma studio
# Mở http://localhost:5555

# Format schema
npx prisma format
```

### JWT Token Issues

- Access token hết hạn sau 15 phút → Frontend tự động refresh
- Refresh token hết hạn sau 30 ngày → User phải login lại
- Nếu token lỗi: Clear cookies và localStorage, login lại

### Admin User Not Working

```bash
# Tạo lại admin user
cd backend
npm run create-admin

# Hoặc fix admin role
npm run fix-admin-role
```

### Build Errors

```bash
# Backend
cd backend
npm run build
# Nếu lỗi TypeScript, kiểm tra tsconfig.json

# Frontend
cd phone-app  # hoặc admin-dashboard
rm -rf .next
npm run build
```

### Development Server Issues

```bash
# Kill tất cả node processes (Windows)
taskkill /F /IM node.exe

# Restart lại từng service
cd backend && npm run dev          # Terminal 1
cd phone-app && npm run dev        # Terminal 2
cd admin-dashboard && npm run dev  # Terminal 3
```

## 📞 Support & Contact

- **Issues**: GitHub Issues
- **Discussions**: GitHub Discussions
- **Email**: (Add if applicable)

## 📄 License

MIT License - xem [LICENSE](./LICENSE) file

## 🔄 Changelog

### v2.0.0 (Current - December 2024)

#### ✨ Features

- ✅ **Complete E-commerce System**
  - Product catalog với categories hierarchy
  - Shopping cart (logged-in + anonymous users)
  - Order management với multiple payment methods
  - Crypto payment support (Wallet, Network, Token, TxHash)
- ✅ **Admin Dashboard** (Next.js 14 + shadcn/ui)
  - Product CRUD với image upload
  - Category management (hierarchical)
  - Order tracking & status updates
  - Customer management
  - Dashboard analytics & revenue charts
- ✅ **Authentication & Authorization**
  - JWT-based auth với refresh token
  - HTTP-only cookie cho refresh token
  - Auto token refresh trong frontend
  - RBAC (USER, ADMIN roles)
- ✅ **Advanced Features**
  - Password reset flow
  - Product variants (color, storage)
  - Product ratings & reviews counter
  - Installment payment option
  - Flexible product specs (JSON field)
  - Static file serving (images)

#### 🛠 Technical Improvements

- Backend chạy trên port 4000 (thay vì 3001)
- Category model dùng hierarchy thay vì enum
- Prisma 6.x với optimized indexes
- Next.js 15 cho phone-app
- React Query cho server state management
- Zustand cho client state management
- shadcn/ui component library
- Comprehensive API testing với .http files

#### 📚 Documentation

- [BACKEND_SUMMARY.md](./BACKEND_SUMMARY.md) - Backend architecture
- [ORDER_FLOW_GUIDE.md](./ORDER_FLOW_GUIDE.md) - Order flow
- [PAYMENT_STATUS_EXPLANATION.md](./PAYMENT_STATUS_EXPLANATION.md) - Payment status
- [admin-dashboard/DESIGN_SYSTEM.md](./admin-dashboard/DESIGN_SYSTEM.md) - UI design system
- [admin-dashboard/ARCHITECTURE.md](./admin-dashboard/ARCHITECTURE.md) - Frontend architecture

### v1.0.0 (Legacy)

- ✅ Basic authentication với JWT
- ✅ Role-based access control (RBAC)
- ✅ User session management
- ✅ Next.js frontend với React
- ✅ PostgreSQL database với Prisma
- ✅ Docker support

---

**Lần cập nhật cuối**: December 21, 2024
