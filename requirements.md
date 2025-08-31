# Airbnb Clone – Backend Requirements Specification

## 📌 Overview
This document outlines the **technical and functional requirements** for key backend features of the Airbnb Clone project.  

The requirements cover **User Authentication**, **Property Management**, and **Booking System**, including API endpoints, input/output specifications, validation rules, and performance considerations.

---

## 1. User Authentication

### Functional Requirements
- Allow users (guests and hosts) to **register** and **log in** securely.
- Provide **session management** using JWT (JSON Web Tokens).
- Ensure secure **password hashing** before storage.

### API Endpoints
1. **Register User**
   - `POST /api/v1/auth/register`
   - **Input:**  
     ```json
     {
       "name": "John Doe",
       "email": "johndoe@example.com",
       "password": "SecurePass123!"
     }
     ```
   - **Output (Success):**
     ```json
     {
       "message": "User registered successfully",
       "user_id": "u12345"
     }
     ```
   - **Validation Rules:**
     - Email must be unique.
     - Password ≥ 8 characters with uppercase, lowercase, number, and special character.
     - Name cannot be empty.

2. **Login User**
   - `POST /api/v1/auth/login`
   - **Input:**
     ```json
     {
       "email": "johndoe@example.com",
       "password": "SecurePass123!"
     }
     ```
   - **Output (Success):**
     ```json
     {
       "token": "jwt_token_here",
       "expires_in": 3600
     }
     ```

3. **Get Current User**
   - `GET /api/v1/auth/me`
   - **Headers:** Authorization: `Bearer <token>`
   - **Output:**
     ```json
     {
       "id": "u12345",
       "name": "John Doe",
       "email": "johndoe@example.com"
     }
     ```

### Performance Criteria
- Registration and login must complete in **< 1 second** under normal load.
- Authentication endpoints should handle at least **100 requests/sec**.

---

## 2. Property Management

### Functional Requirements
- Allow hosts to **add, update, and delete properties**.
- Allow guests to **view and search properties**.
- Store details such as **title, description, price, location, images, and amenities**.

### API Endpoints
1. **Create Property**
   - `POST /api/v1/properties`
   - **Input:**
     ```json
     {
       "title": "Modern Apartment",
       "description": "A cozy apartment near the beach",
       "price_per_night": 120,
       "location": "Nairobi, Kenya",
       "amenities": ["WiFi", "Air Conditioning", "Kitchen"],
       "images": ["url1.jpg", "url2.jpg"]
     }
     ```
   - **Output:**
     ```json
     {
       "property_id": "p98765",
       "message": "Property created successfully"
     }
     ```

2. **Get Properties**
   - `GET /api/v1/properties?location=Nairobi&price_max=200`
   - **Output:**
     ```json
     [
       {
         "id": "p98765",
         "title": "Modern Apartment",
         "price_per_night": 120,
         "location": "Nairobi, Kenya",
         "amenities": ["WiFi", "Air Conditioning"]
       }
     ]
     ```

3. **Update Property**
   - `PUT /api/v1/properties/{id}`
   - **Input:** Same as Create but only changed fields required.
   - **Output:**
     ```json
     { "message": "Property updated successfully" }
     ```

4. **Delete Property**
   - `DELETE /api/v1/properties/{id}`
   - **Output:**
     ```json
     { "message": "Property deleted successfully" }
     ```

### Validation Rules
- Price must be > 0.
- Title and description cannot be empty.
- Location must be valid (lat/lon or city name).

### Performance Criteria
- Property search results must load in **< 2 seconds** for up to **10,000 listings**.
- Support pagination for listing results.

---

## 3. Booking System

### Functional Requirements
- Allow guests to **book properties** for specific dates.
- Ensure **availability check** before confirming booking.
- Support **payment integration** (linked to Payment module).
- Track booking **status**: Pending, Confirmed, Canceled.

### API Endpoints
1. **Create Booking**
   - `POST /api/v1/bookings`
   - **Input:**
     ```json
     {
       "property_id": "p98765",
       "user_id": "u12345",
       "start_date": "2025-09-10",
       "end_date": "2025-09-15",
       "guests": 2
     }
     ```
   - **Output:**
     ```json
     {
       "booking_id": "b56789",
       "status": "Pending Payment"
     }
     ```

2. **Get User Bookings**
   - `GET /api/v1/bookings/user/{user_id}`
   - **Output:**
     ```json
     [
       {
         "booking_id": "b56789",
         "property_id": "p98765",
         "status": "Confirmed",
         "start_date": "2025-09-10",
         "end_date": "2025-09-15"
       }
     ]
     ```

3. **Cancel Booking**
   - `PUT /api/v1/bookings/{id}/cancel`
   - **Output:**
     ```json
     { "message": "Booking canceled successfully" }
     ```

### Validation Rules
- Start date must be before end date.
- Dates must not overlap with an existing confirmed booking.
- Guests must be ≥ 1.

### Performance Criteria
- Availability check must complete in **< 1 second**.
- Handle at least **50 concurrent bookings** without data conflicts.

---

## ✅ Deliverables
- `requirements.md` (this file in root directory)
- Contains detailed **technical + functional requirements** for:
  - User Authentication
  - Property Management
  - Booking System

---


