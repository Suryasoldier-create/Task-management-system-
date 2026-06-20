# Task Management System

**Internship Take-Home Assignment - Full-Stack Task Management Application**

Welcome to Task Manager, a take-home assignment showcasing a modern task management application. Users can register, log in, and manage their daily tasks—create, edit, delete, filter, and sort—through a responsive Next.js frontend and a secure Express + Prisma backend. Built with:
- Next.js (App Router)
- Node.js & Express
- PostgreSQL via Prisma ORM
- JWT authentication with bcrypt-hashed passwords
- Tailwind CSS for UI styling
Follow the setup guide below to get started.

## 🚀 Features

### Authentication
- User registration and login with email/password
- Secure JWT-based authentication
- Password hashing with bcrypt
- Protected routes and user session management

### Task Management
- **CRUD Operations**: Create, read, update, and delete tasks
- **Task Properties**: Title, description, due date, and status
- **Status Toggle**: Switch between pending and completed states
- **Task Validation**: Input validation on both client and server

### Filtering & Sorting
- **Filters**: View all tasks, pending only, or completed only
- **Sorting Options**: Sort by creation date, due date, or title
- **Sort Order**: Ascending or descending order

### User Interface
- **Responsive Design**: Works seamlessly on desktop and mobile
- **Modern UI**: Clean design with Tailwind CSS
- **Loading States**: Visual feedback during operations
- **Error Handling**: User-friendly error messages
- **Real-time Updates**: Immediate UI updates after actions

## 🛠 Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Prisma ORM** - Database toolkit
- **PostgreSQL** - Database
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing
- **Zod** - Input validation

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework
- **React Hook Form** - Form handling
- **Axios** - HTTP client
- **js-cookie** - Cookie management

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Node.js** (v18 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js)
- **PostgreSQL** (v12 or higher) - [Download here](https://www.postgresql.org/download/)
  - **Alternative**: Docker (easier setup) - [Download here](https://www.docker.com/)
- **Git** (optional, for version control)

**Note**: This README includes both traditional PostgreSQL setup and Docker setup options.

## 🚀 Setup Instructions

### 1. Download and Setup Project

```bash
# If you received this as a ZIP file, extract it
# If cloning from repository:
git clone [repository-url]
cd task-manager
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env
```

### 3. Configure Environment Variables

Edit `backend/.env` with these values:

**For Docker setup:**
```env
# Database (Docker)
DATABASE_URL="postgresql://postgres:password123@localhost:5432/taskmanager"

# JWT
JWT_SECRET="super-secret-jwt-key-for-homework-assignment-2025"
JWT_EXPIRES_IN="7d"

# Server
PORT=3001
NODE_ENV="development"

# CORS
FRONTEND_URL="http://localhost:3000"
```

**For Local PostgreSQL:**
```env
# Database (Local PostgreSQL)
DATABASE_URL="postgresql://postgres:your_password@localhost:5432/taskmanager"

# JWT
JWT_SECRET="super-secret-jwt-key-for-homework-assignment-2025"
JWT_EXPIRES_IN="7d"

# Server
PORT=3001
NODE_ENV="development"

# CORS
FRONTEND_URL="http://localhost:3000"
```

**Important**: Replace `your_password` with your actual PostgreSQL password if using local installation.

### 4. Database Setup

**Option A: Using Docker (Recommended - Easier Setup)**

```bash
# Start PostgreSQL container
docker run --name taskmanager-postgres \
  -e POSTGRES_DB=taskmanager \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=password123 \
  -p 5432:5432 -d postgres:15

# Wait 10 seconds for container to start, then run migrations
npm run db:generate
npm run db:migrate
```

**Option B: Using Local PostgreSQL Installation**

```bash
# Create database (run in psql or PostgreSQL admin tool)
CREATE DATABASE taskmanager;

# Then run Prisma commands
npm run db:generate
npm run db:migrate

# Optional: Open Prisma Studio to view data
npm run db:studio
```

### 5. Frontend Setup

```bash
# Navigate to frontend directory (from project root)
cd frontend

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local
```

Edit `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL="http://localhost:3001/api"
```

### 6. Start the Application

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

The application will be available at:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001
- **API Health Check**: http://localhost:3001/api/health

### 7. Verify Setup

**Quick Health Check:**
```bash
# Test backend is running
curl http://localhost:3001/api/health
# Should return: {"status":"OK","message":"Task Manager API is running"}
```

**Full Test Workflow:**
1. Open http://localhost:3000 in your browser
2. Click "Register" and create a new account
3. You should be redirected to the dashboard
4. Create a test task and verify it appears
5. Try toggling task status and filtering

If any step fails, check the troubleshooting section below.

## 📁 Project Structure

```
task-manager/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   ├── auth.js          # Authentication routes
│   │   │   └── tasks.js         # Task CRUD routes
│   │   ├── middleware/
│   │   │   └── auth.js          # JWT authentication middleware
│   │   └── utils/
│   │       ├── auth.js          # Auth utilities
│   │       ├── prisma.js        # Database client
│   │       └── validation.js    # Input validation schemas
│   ├── prisma/
│   │   └── schema.prisma        # Database schema
│   ├── index.js                 # Server entry point
│   ├── package.json
│   └── .env
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   ├── dashboard/
│   │   │   ├── layout.tsx       # Root layout
│   │   │   ├── page.tsx         # Home page
│   │   │   └── globals.css      # Global styles
│   │   ├── components/
│   │   │   ├── TaskForm.tsx     # Task creation form
│   │   │   └── TaskItem.tsx     # Individual task component
│   │   ├── lib/
│   │   │   ├── api.ts           # API client
│   │   │   ├── auth.ts          # Client auth utilities
│   │   │   └── validations.ts   # Form validation schemas
│   │   └── types/
│   │       └── index.ts         # TypeScript interfaces
│   ├── package.json
│   └── .env.local
└── README.md
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Tasks (Protected)
- `GET /api/tasks` - Get user's tasks with filtering/sorting
- `POST /api/tasks` - Create a new task
- `GET /api/tasks/:id` - Get a specific task
- `PUT /api/tasks/:id` - Update a task
- `PATCH /api/tasks/:id/toggle` - Toggle task status
- `DELETE /api/tasks/:id` - Delete a task

### Query Parameters for GET /api/tasks:
- `status`: `all` | `pending` | `completed` (default: `all`)
- `sortBy`: `createdAt` | `dueDate` | `title` (default: `createdAt`)
- `sortOrder`: `asc` | `desc` (default: `desc`)
- `page`: number (default: `1`)
- `limit`: number (default: `10`)

## 🧪 Usage Examples

### Registration
```bash
curl -X POST http://localhost:3001/api/auth/register \\
  -H "Content-Type: application/json" \\
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Login
```bash
curl -X POST http://localhost:3001/api/auth/login \\
  -H "Content-Type: application/json" \\
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Create Task
```bash
curl -X POST http://localhost:3001/api/tasks \\
  -H "Content-Type: application/json" \\
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \\
  -d '{
    "title": "Complete project",
    "description": "Finish the task management system",
    "dueDate": "2025-10-15T10:00:00Z"
  }'
```

## 🔐 Security Features

- **Password Security**: Bcrypt hashing with salt rounds
- **JWT Authentication**: Secure token-based authentication
- **Input Validation**: Server-side validation using Zod
- **CORS Protection**: Configured for specific origins
- **SQL Injection Prevention**: Prisma ORM with parameterized queries
- **XSS Protection**: Input sanitization and validation

## 📱 User Interface Features

### Dashboard
- **Task Statistics**: Overview cards showing total, pending, and completed tasks
- **Quick Actions**: Add new tasks with a single click
- **Responsive Design**: Optimized for all screen sizes

### Task Management
- **Visual Status**: Color-coded task status indicators
- **Due Date Alerts**: Overdue tasks highlighted in red
- **One-Click Actions**: Toggle status and delete tasks easily
- **Detailed View**: Full task information with timestamps

### Form Handling
- **Real-time Validation**: Immediate feedback on form inputs
- **Error States**: Clear error messages for failed operations
- **Loading Indicators**: Visual feedback during API calls

## 🚀 Deployment

### Backend Deployment (Railway/Heroku)

1. **Environment Variables**: Set all required environment variables
2. **Database**: Use a managed PostgreSQL service
3. **Build Command**: `npm install && npx prisma generate`
4. **Start Command**: `npm start`

### Frontend Deployment (Vercel/Netlify)

1. **Environment Variables**: Set `NEXT_PUBLIC_API_URL`
2. **Build Command**: `npm run build`
3. **Output Directory**: `.next`

### Docker Deployment

Create `Dockerfile` for backend:
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npx prisma generate
EXPOSE 3001
CMD ["npm", "start"]
```

## ✅ Assignment Evaluation Checklist

### Core Requirements Implemented
- ✅ **User Authentication**: Registration, login, logout with JWT
- ✅ **Task CRUD Operations**: Create, read, update, delete tasks
- ✅ **Task Properties**: Title, description, due date, status
- ✅ **Status Management**: Toggle between pending/completed
- ✅ **Filtering**: View all, pending only, or completed tasks
- ✅ **Sorting**: By date created, due date, or title (asc/desc)
- ✅ **Responsive Design**: Works on desktop and mobile
- ✅ **Input Validation**: Both client and server-side
- ✅ **Error Handling**: User-friendly error messages
- ✅ **Security**: Password hashing, protected routes, SQL injection prevention

### Technical Implementation
- ✅ **Backend**: Node.js + Express + Prisma + PostgreSQL
- ✅ **Frontend**: Next.js 14 + TypeScript + Tailwind CSS
- ✅ **Database**: Proper schema with relationships
- ✅ **API Design**: RESTful endpoints with proper HTTP methods
- ✅ **Code Quality**: Clean, organized, and documented

## 🧪 Testing

### Automated Testing
```bash
# Backend health check
curl http://localhost:3001/api/health

# Frontend build test
cd frontend && npm run build
```

### Manual Testing Scenarios
1. **Registration Flow**: Create account → Auto-login → Dashboard redirect
2. **Authentication**: Login/logout functionality
3. **Task Management**: Create → View → Edit → Delete → Toggle status
4. **Filtering**: Test all filter options (all/pending/completed)
5. **Sorting**: Test all sort combinations
6. **Responsive Design**: Test on mobile and desktop sizes
7. **Error Handling**: Test invalid inputs and network errors

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Verify PostgreSQL is running
   - Check DATABASE_URL in .env
   - Ensure database exists

2. **CORS Errors**
   - Verify FRONTEND_URL in backend .env
   - Check API URL in frontend .env.local

3. **Authentication Issues**
   - Verify JWT_SECRET is set
   - Check token expiration
   - Clear browser cookies if needed

4. **Build Errors**
   - Delete node_modules and package-lock.json
   - Run `npm install` again
   - Check Node.js version compatibility

## 📞 Support

If you encounter any issues or have questions:

1. Check the troubleshooting section
2. Review the API documentation
3. Verify environment variables are correctly set
4. Ensure all dependencies are installed

## 🏗 Development

### Adding New Features

1. **Backend**: Add routes in `src/routes/`, middleware in `src/middleware/`
2. **Frontend**: Add components in `src/components/`, pages in `src/app/`
3. **Database**: Update `prisma/schema.prisma` and run migrations

### Code Style

- Use consistent formatting with Prettier
- Follow TypeScript best practices
- Write meaningful commit messages
- Add JSDoc comments for complex functions

---

Built with ❤️ using modern web technologies for efficient task management.