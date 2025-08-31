# Airbnb Clone Backend – Features and Functionalities

## 📌 Overview
This document outlines the **key features and functionalities** of the Airbnb Clone backend.  
It is based on the project requirements provided in the ALX Software Engineering program.  

A **visual feature diagram** has also been created using **Draw.io**, exported as `airbnb_features.png`, and stored in this directory.

---

## 🔑 Core Features

### 1. User Management & Authentication
- User registration (sign-up) with unique email and secure password.
- User login (sign-in) with authentication tokens (JWT/session).
- Profile management:
  - Update profile information (name, contact details).
  - Upload/change profile picture.
- Role differentiation:
  - **Guest** – can search and book properties.
  - **Host** – can list and manage properties.
- Password management:
  - Password reset via email/OTP.
  - Password update when logged in.

---

### 2. Property Management
- Host can:
  - Create property listings with title, description, price, and images.
  - Update property details (price, availability, description).
  - Delete property listings.
- Property details:
  - Location (address, city, country).
  - Pricing (per night, per stay).
  - Amenities (WiFi, parking, etc.).
  - Availability calendar.
- Search functionality:
  - Search by city/country.
  - Filter by price, amenities, and property type.
- Image storage & retrieval for listings.

---

### 3. Booking System
- Guests can:
  - Browse available properties.
  - View availability calendar.
  - Create a booking (select check-in/check-out dates).
- Booking states:
  - Pending
  - Confirmed
  - Cancelled
- Hosts can:
  - Accept or reject booking requests.
  - View booking history.
- Guests can:
  - View and cancel their bookings.

---

### 4. Payment System
- Support multiple payment methods:
  - Credit/Debit card.
  - Mobile money (e.g., M-Pesa).
- Payment workflows:
  - Full payment.
  - Partial/instalment payment (if supported).
- Transaction history for users.
- Refund processing in case of cancellation.

---

### 5. Reviews & Ratings
- Guests can review properties after completed stays.
- Review includes:
  - Star rating (1–5).
  - Text comment.
- Hosts can view feedback on their properties.
- Reviews are publicly visible for other guests.

---

### 6. Admin Features (Optional Advanced)
- Admin dashboard to:
  - Manage users (suspend, delete accounts).
  - Manage properties and content.
  - Monitor bookings and transactions.
- Reporting & analytics.

---

## 📊 Visual Feature Diagram
A **Draw.io diagram** illustrating the features and their relationships has been created.  
Exported as:

- `airbnb_features.drawio` – editable source file.  
- `airbnb_features.png` – exported image for documentation.  

Both files are stored in this directory.

---

## ✅ Deliverables
- `features-and-functionalities/README.md` (this file).  
- `features-and-functionalities/airbnb_features.png` (exported diagram).  
- `features-and-functionalities/airbnb_features.drawio` (source diagram).  

---

## 👨‍💻 Author
- **Your Name** – ALX Software Engineering Student
