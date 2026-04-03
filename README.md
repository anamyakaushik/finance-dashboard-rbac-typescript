# Finance Dashboard Backend

**Backend Developer Assignment**  
**Submitted to: Zorvyan Technologies**

A secure, scalable, and production-ready backend for a Finance Dashboard with robust **Role-Based Access Control (RBAC)**.

## Highlights

- Full JWT Authentication System
- Role-Based Access Control (Viewer, Analyst, Admin) with middleware protection
- Complete Financial Records CRUD operations with filtering
- Advanced Dashboard Analytics using MongoDB Aggregation Pipeline
- Clean, maintainable, and well-documented code structure

## Features

- User registration and login with JWT
- Role-based authorization (3 roles)
- Financial records management (Income & Expense)
- Dashboard with:
  - Total Income, Total Expenses, Net Balance
  - Category-wise totals
  - Recent Activity
  - Monthly trends
- Input validation using Zod
- Proper error handling and logging

## Tech Stack

- Node.js + Express.js (TypeScript)
- MongoDB + Mongoose
- JWT Authentication
- Zod Validation

## Roles & Permissions

| Role       | View Records | Create/Update Records | Dashboard Access | Manage Users |
|------------|--------------|------------------------|------------------|--------------|
| **Viewer**    | ✅           | ❌                     | ✅               | ❌           |
| **Analyst**   | ✅           | ✅                     | ✅               | ❌           |
| **Admin**     | ✅           | ✅                     | ✅               | ✅           |

## How to Run

1. `npm install`
2. Create `.env` file and add your MongoDB URI + JWT_SECRET
3. `npm run dev`

## Test Credentials

- **Admin**: `admin@finance.com` / `admin123`

## API Endpoints

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/records`
- `GET /api/records`
- `GET /api/dashboard/summary`

## What Makes This Project Strong

- Proper RBAC implementation using custom middleware
- Efficient dashboard calculations using MongoDB aggregation
- Separation of concerns (Controllers, Routes, Middleware, Models)
- TypeScript for better type safety and maintainability
- Focus on code quality and business logic

This project covers all the requirements mentioned in the assignment with good architecture and attention to detail.

---

**Submitted by:**  Anamya kaushik
**Position:** Backend Developer  
**Date:** April 2026