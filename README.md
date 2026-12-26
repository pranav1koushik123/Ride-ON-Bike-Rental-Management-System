# Ride-ON | Bike Rental Management System

A full-stack Bike Rental Management System built using **Django REST Framework, React, and MySQL**. The application provides a platform for customers to browse bikes, manage rental bookings, make payments, and submit reviews, while administrators manage bikes, bookings, payments, and customer activity.

This project was developed to gain practical experience in backend development, REST API design, database integration, authentication, business logic implementation, and full-stack application development.

---

## Project Overview

Ride-ON is designed to simplify the bike rental process by providing separate functionalities for customers and administrators.

Customers can register, verify their email, log in securely, browse available bikes, create bookings, track rental activity, and submit reviews.

Administrators can manage bike inventory, monitor bookings, complete rentals, manage payments, and view dashboard statistics.

The application follows a frontend-backend architecture, with React communicating with Django REST Framework through RESTful APIs.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS3 |
| Frontend Tooling | Vite |
| Backend | Python, Django 5.2, Django REST Framework |
| Database | MySQL |
| Authentication | JWT (JSON Web Tokens) |
| Email Services | Gmail SMTP, Email OTP Verification |
| API Documentation | drf-spectacular, Swagger UI |
| API Integration | Axios |
| UI & Animation | CSS, Framer Motion |
| Development Tools | VS Code, Postman, Git, GitHub |

## Key Features

### 1. Authentication and User Management
- Customer registration and login.
- Email-based OTP verification.
- JWT-based authentication.
- Protected API endpoints.
- Role-based access for customers and administrators.
- Customer profile management.

### 2. Bike Management
- View available bikes.
- Display bike details and rental prices.
- Manage bike inventory.
- Track bike availability.
- Support bike statuses such as Available, Booked, Maintenance, and Sold.
- Admin bike management functionality.

### 3. Booking Management
- Customers can create bike rental bookings.
- Validate bike availability before booking.
- Prevent overlapping bookings.
- Restrict customers from creating multiple active bookings.
- Calculate rental duration and total rental charges.
- Support minimum rental duration and billing rules.
- Manage booking statuses: Active, Completed, and Cancelled.

### 4. Rental Billing
- Calculate rental charges based on rental duration.
- Handle partial rental hours using billing rules.
- Apply additional charges for late returns.
- Maintain booking and billing information.

### 5. Payment Management
- Support Cash, UPI, and Card payment methods.
- Generate UPI payment QR codes.
- Maintain payment statuses such as Pending, Success, Failed, and Refunded.
- Allow administrators to verify pending payments.
- Maintain payment history for customers.

**Note:** UPI payments currently use an admin-assisted verification workflow. A live payment gateway integration such as Razorpay is not claimed as part of the current implementation.

### 6. Customer Reviews
- Customers can submit reviews for eligible bookings.
- Rating system from 1 to 5.
- One review per booking.
- Display customer feedback.
- Administrators can view customer reviews.

### 7. Admin Dashboard
- Dashboard statistics.
- Bike inventory management.
- Booking management.
- Payment verification.
- Customer review management.
- Search and filter functionality for administrative records.

## Backend Architecture and Concepts Applied

This project helped me apply practical backend development concepts rather than relying only on basic CRUD operations.

### Django REST Framework
- ModelSerializer for converting model instances into API representations.
- APIView and ViewSet-based API development.
- Generic views and reusable API functionality.
- Custom permissions and authentication.
- Serializer-level data validation.
- Custom API actions for business operations.

### Database Design and ORM
- MySQL database integration.
- Django ORM for database operations.
- Model relationships using ForeignKey and OneToOneField.
- Primary keys, unique constraints, and relational data management.
- Query filtering and related-object optimization using `select_related`.
- Database migrations and schema management.

### Business Logic and Backend Engineering
- Separation of business logic into service-layer functions.
- Validation of booking availability and rental duration.
- Prevention of duplicate or conflicting bookings.
- Rental billing and late-return calculations.
- Transaction-safe operations using database transactions where required.
- Role-based authorization and protected resources.

### API Development
- Designing RESTful endpoints.
- Handling GET, POST, PUT, PATCH, and DELETE operations.
- HTTP status codes and structured API responses.
- Query parameters, filtering, and search.
- JWT authentication.
- API documentation using Swagger.

## Project Structure

```text
Ride-ON-Bike-Rental/
│
├── bike_rental/
│   ├── apps/
│   │   ├── accounts/
│   │   ├── bookings/
│   │   ├── payments/
│   │   ├── reviews/
│   │   └── otp/
│   │
│   ├── bikes/
│   ├── config/
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   ├── assets/
│   │   └── ...
│   │
│   ├── package.json
│   └── ...
│
├── .gitignore
└── README.md
```

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Python 3.10 or later (use a version compatible with the project dependencies).
- Node.js and npm.
- MySQL Server.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/pranav1koushik123/Ride-ON-Bike-Rental.git
```

```bash
cd Ride-ON-Bike-Rental
```

### 2. Backend Setup

Navigate to the Django backend:

```bash
cd bike_rental
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Database Configuration

Create a MySQL database for the project.

Configure the database credentials and other required environment variables in a `.env` file according to the Django settings.

Do not commit your actual `.env` file or database credentials to GitHub.

### 4. Run Migrations

```bash
python manage.py makemigrations
```

```bash
python manage.py migrate
```

### 5. Start the Backend Server

```bash
python manage.py runserver
```

Backend runs at:

`http://127.0.0.1:8000/`

API documentation:

`http://127.0.0.1:8000/api/docs/`

### 6. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm run dev
```

Open the local URL displayed by Vite in your terminal.

---

## What I Learned From This Project

Building Ride-ON helped me understand how a full-stack application works beyond individual tutorials and isolated coding exercises.

Some of the major concepts I practiced include:

- Building REST APIs using Django REST Framework.
- Designing relational database models using MySQL and Django ORM.
- Implementing JWT authentication and role-based permissions.
- Integrating email OTP verification.
- Writing custom business logic for real-world booking scenarios.
- Handling database relationships and query optimization.
- Separating API views, serializers, and service-layer logic.
- Connecting React frontend components with backend APIs using Axios.
- Managing application state and authentication tokens.
- Debugging API integration and database issues.
- Documenting APIs and managing source code using Git and GitHub.

## Future Improvements

The project can be extended with:

- Razorpay payment gateway integration.
- Automated payment confirmation and refund handling.
- Automated testing using Django TestCase and APIClient.
- Backend and frontend deployment.
- Docker-based development and deployment.
- Redis caching for frequently accessed data.
- Background tasks for email notifications.
- CI/CD pipeline integration.

## Developer

**Pranav Koushik**

Aspiring Python Backend Developer | Django REST Framework Developer

Interested in backend engineering, REST API development, database design, and building scalable web applications.

- GitHub: https://github.com/pranav1koushik123
- LinkedIn: [Add your LinkedIn profile URL]

---

*Ride-ON was developed as a hands-on full-stack project to strengthen my understanding of Python backend development, Django REST Framework, relational databases, API design, and frontend-backend integration.*

<img width="1600" height="755" alt="WhatsApp Image 2026-12-26 at 12 35 56 PM" src="https://github.com/user-attachments/assets/96b955b9-9c6c-4f8f-bfac-6bacfc2ea749" />

<img width="1600" height="771" alt="WhatsApp Image 2026-12-26 at 12 35 56 PM (1)" src="https://github.com/user-attachments/assets/52f45235-6d89-4af0-bbde-d7de20a96c7f" />

<img width="1600" height="774" alt="WhatsApp Image 2026-12-26 at 12 35 56 PM (2)" src="https://github.com/user-attachments/assets/4081961e-68c5-4257-b791-6db76827deba" />


<img width="1600" height="770" alt="WhatsApp Image 2026-12-26 at 12 35 56 PM (3)" src="https://github.com/user-attachments/assets/1d6cc038-2fcc-499f-ad30-caaf16dcde84" />

<img width="1600" height="746" alt="WhatsApp Image 2026-12-26 at 12 35 56 PM (4)" src="https://github.com/user-attachments/assets/fc997815-6b90-481c-b50d-0fbc132bac0b" />

<img width="1600" height="762" alt="WhatsApp Image 2026-12-26 at 12 35 56 PM (5)" src="https://github.com/user-attachments/assets/a12d3efb-1c40-4811-87cd-0ed280f774c0" />

<img width="1600" height="773" alt="WhatsApp Image 2026-12-26 at 12 36 26 PM" src="https://github.com/user-attachments/assets/b9b3833f-8131-4a08-b563-82fe172e6f97" />

<img width="1600" height="766" alt="WhatsApp Image 2026-12-26 at 12 36 26 PM (1)" src="https://github.com/user-attachments/assets/28e87e56-0c0f-4537-9a59-a35a2c9b4a8b" />

<img width="1600" height="767" alt="WhatsApp Image 2026-12-26 at 12 35 56 PM (6)" src="https://github.com/user-attachments/assets/6a1dbfb9-5c4c-437c-b894-c528a042e501" />

<img width="1600" height="761" alt="WhatsApp Image 2026-12-26 at 12 35 56 PM (7)" src="https://github.com/user-attachments/assets/38d650e3-9c22-4155-a474-14fed11b65dc" />
