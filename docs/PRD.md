 CineBook — Product Requirements Document (PRD)

Project: CineBook  
Version: 1.0  
Project Type: Java Full Stack Web Application

 1. Project Overview

CineBook is an online movie ticket booking web application. Users can browse movies, view movie details, find theatres and showtimes, select seats, and book tickets online.

 2. Problem Statement

People need an easy way to discover movies, find showtimes, select seats, and book movie tickets without visiting the theatre physically.

CineBook aims to provide these functionalities through a user-friendly web application.

3. User Roles

Customer
- Register and log in.
- Browse available movies.
- Search for movies.
- View movie information.
- Select theatres and showtimes.
- Select seats.
- Book tickets.
- View booking history.

 Admin
- Log in to the admin dashboard.
- Add new movies.
- Update movie details.
- Remove movies.
- Manage theatres.
- Manage screens.
- Manage showtimes.
- View customer bookings.

4. Functional Requirements

 Authentication
- Customer registration.
- Customer login.
- Logout.
- Role-based authorization.

 Movie Management
- Display movies.
- Search movies.
- View movie details.
- Categorize movies.

 Theatre Management
- Display theatres.
- Manage theatre details.
- Manage screens.

 Showtime Management
- Create showtimes.
- Assign movies to screens.
- Set show dates and times.

 Seat Booking
- Display seat layout.
- Display available and booked seats.
- Allow customers to select seats.
- Prevent double booking.

 Booking Management
- Confirm booking.
- Generate booking reference.
- View booking history.
- Cancel bookings according to our rules.

 Payment
- Simulate payment.
- Display payment status.

 Admin Management
- Manage movies.
- Manage theatres.
- Manage screens.
- Manage showtimes.
- View bookings.

 5. Technology Stack

- Frontend: React
- Backend: Java and Spring Boot
- Database: MySQL
- ORM: Spring Data JPA / Hibernate
- Security: Spring Security and JWT
- Build Tool: Maven
- API Testing: Postman
- Version Control: Git and GitHub

 6. Non-Functional Requirements

- Secure user authentication.
- Responsive website design.
- Reliable booking process.
- Prevent duplicate seat bookings.
- Maintainable code structure.
- Proper error handling.
- Database consistency.

7. Project Scope

The initial version will use simulated payments. We will develop the application module by module and test each feature before moving forward.

 8. Future Enhancements

- Real payment gateway.
- Email ticket confirmation.
- QR-code tickets.
- Movie recommendations.
- Online cancellation and refund workflow.
- Deployment to cloud hosting.

 9. Project Goal

Build a complete Java Full Stack movie booking application that demonstrates frontend development, backend development, database design, REST API integration, authentication, testing, and deployment.
