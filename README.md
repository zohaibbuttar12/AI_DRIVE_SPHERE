# 🚗 Smart Vehicle Booking, Tracking & IoT Management System

A modern web-based Final Year Project developed using **Next.js, TypeScript, Firebase, Supabase, Tailwind CSS, and ESP32 IoT**. The system allows administrators to manage vehicles, verify owners, monitor live GPS locations, control vehicle ignition remotely, manage bookings, generate agreements, and provide vehicle owners with a secure dashboard.

---

## 📌 Project Overview

This project provides a centralized platform for vehicle management with real-time tracking and IoT integration.

### Admin can:

- Manage vehicles
- Approve CNIC verification
- Monitor live GPS location
- Control IoT relay (Engine ON/OFF)
- Manage bookings
- Generate agreements
- View vehicle status

### Vehicle Owner can:

- Register/Login
- View booked vehicles
- Track vehicle location
- View agreements
- Update profile
- Make booking payments

---

## ✨ Features

- Secure Authentication
- Admin Dashboard
- Owner Dashboard
- Vehicle Management
- Booking Management
- CNIC Verification
- Digital Agreements
- Live GPS Tracking
- IoT Relay Control
- Firebase Realtime Database
- Supabase Database
- Payment Integration
- Responsive Design

---

## 🛠 Tech Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- Shadcn UI

### Backend

- Next.js API Routes
- Supabase

### Database

- Supabase PostgreSQL
- Firebase Realtime Database

### Hardware

- ESP32
- GPS Module
- Relay Module

---

## 📁 Project Structure

```text
app/
├── admin/
├── dashboard/
├── auth/
├── api/

components/
├── admin/
├── dashboard/
├── landing/
├── iot/
├── ui/

hooks/
lib/
scripts/
migrations/
styles/
```

---

## 📡 System Architecture

```text
ESP32 + GPS Module
        │
        ▼
Firebase Realtime Database
        │
        ▼
Next.js Web Application
        │
 ┌──────┴──────┐
 ▼             ▼
Admin      Owner Dashboard
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/project-name.git
```

Install dependencies

```bash
npm install
```

Run the project

```bash
npm run dev
```

Open

```
http://localhost:3000
```

---

## 🔑 Environment Variables

Create a `.env.local` file.

```env
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_DATABASE_URL=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=

NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

---

## 📂 Main Modules

- Authentication
- Vehicle Management
- Booking System
- Agreement Management
- CNIC Verification
- IoT Control Panel
- Live GPS Tracking
- Payment System
- Profile Management

---

## 🔥 Firebase Stores

- GPS Coordinates
- Relay Status
- Vehicle Status
- Live Tracking Data

---

## 🗄 Supabase Stores

- Users
- Vehicles
- Bookings
- Agreements
- Payments
- Profiles

---

## 🔌 API Routes

- `/api/vehicles`
- `/api/bookings`
- `/api/tracking`
- `/api/iot`
- `/api/payments`
- `/api/profile`
- `/api/agreements`

---

## 📸 Screenshots

Add screenshots of:

- Home Page
- Login
- Admin Dashboard
- Owner Dashboard
- Vehicle Management
- Booking Page
- Live GPS Tracking
- IoT Control Panel
- Firebase Database

---

## 🚀 Future Improvements

- Mobile Application
- Push Notifications
- Geofencing
- Route History
- Speed Monitoring
- AI-based Vehicle Theft Detection

---

## 👨‍💻 Author

**Zohaib Hassan**

Bachelor of Science in Computer Science

Final Year Project – 2026

---

## 📄 License

This project was developed for educational purposes as a Final Year Project.