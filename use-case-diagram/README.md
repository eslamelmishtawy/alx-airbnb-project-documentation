# Use Case Diagram - Airbnb Clone Backend System

## Overview

This use case diagram visualizes the interactions between different actors and the Airbnb Clone backend system. It captures all the key functionalities outlined in the project requirements, showing how users (guests, hosts, and admins) interact with the system and external services.

## Actors

### Primary Actors (Human Users)

1. **Guest** 🔵
   - Users who search for and book properties
   - Can register, login, manage profiles, and leave reviews
   - Primary consumers of the platform

2. **Host** 🟢
   - Property owners who list their properties
   - Can manage listings, handle bookings, and respond to reviews
   - Revenue generators for the platform

3. **Admin** 🟠
   - System administrators who manage the platform
   - Have access to all system data and analytics
   - Responsible for platform maintenance and oversight

### Secondary Actors (External Systems)

4. **Payment System (Stripe/PayPal)** 🔴
   - External payment processing services
   - Handles secure payment transactions
   - Manages payouts and refunds

5. **Email Service (SendGrid)** 🟣
   - External email delivery service
   - Sends notifications and communications
   - Ensures reliable message delivery

6. **OAuth Provider (Google/Facebook)** 🟣
   - External authentication services
   - Provides secure social login options
   - Simplifies user registration process

## Use Cases by Category

### 1. User Management 👥

#### Authentication & Registration
- **Register User**: New users can sign up as guests or hosts
- **User Login**: Existing users can authenticate with email/password
- **OAuth Login**: Alternative authentication via Google/Facebook
- **Manage Profile**: Users can update personal information and preferences

### 2. Property Management 🏠

#### For Hosts
- **Create Property Listing**: Add new properties with details, photos, and pricing
- **Edit/Update Listing**: Modify existing property information
- **Delete Listing**: Remove properties from the platform
- **Upload Property Images**: Add visual content to enhance listings

#### For All Users
- **View Property Listings**: Browse available properties
- **Search Properties**: Find properties using various criteria
- **Filter Properties**: Narrow results by location, price, amenities, etc.

### 3. Booking Management 📅

#### Guest Actions
- **Create Booking**: Reserve properties for specific dates
- **Cancel Booking**: Cancel reservations according to policy
- **View Bookings**: Check booking history and status

#### Host Actions
- **Confirm Booking**: Accept or approve guest reservations
- **Cancel Booking**: Cancel bookings from host side
- **View Bookings**: Monitor all property bookings

### 4. Payment Processing 💳

- **Process Payment**: Handle guest payments securely
- **Receive Payout**: Distribute earnings to hosts
- **Process Refund**: Return payments for cancelled bookings

### 5. Reviews & Ratings ⭐

- **Submit Review and Rating**: Guests can rate and review properties
- **Respond to Reviews**: Hosts can reply to guest feedback
- **View Reviews**: All users can read property reviews

### 6. Notifications 📧

- **Send Email Notifications**: System-generated email alerts
- **Receive In-App Notifications**: Real-time platform notifications

### 7. File Management 📁

- **Upload Property Images**: Add photos to property listings
- **Upload Profile Photo**: Personalize user profiles with images

### 8. Administrative Functions 👑

- **Manage Users**: Oversee user accounts and permissions
- **Manage All Listings**: Monitor and moderate property listings
- **Manage All Bookings**: Oversee booking transactions
- **Manage Payments and Transactions**: Handle financial operations
- **View System Analytics**: Access platform performance data
- **Generate Reports**: Create business intelligence reports

## Relationships

### Include Relationships
- **User Login** includes **OAuth Login**: OAuth is an alternative authentication method
- **Create Booking** includes **Send Notifications**: Booking creation triggers notifications

### Extend Relationships
- **Process Refund** extends **Cancel Booking**: Refunds may be processed when bookings are cancelled

## Key Features Highlighted

### Security & Authentication
- Multi-factor authentication options (email/password + OAuth)
- Role-based access control (Guest, Host, Admin)
- Secure payment processing through external providers

### Scalability Considerations
- External service integration for payments and notifications
- Modular use case design supporting system growth
- Clear separation of concerns between user roles

### User Experience
- Comprehensive search and filtering capabilities
- Review and rating system for quality assurance
- Real-time notifications for important events

### Business Operations
- Complete booking lifecycle management
- Automated payment processing and payouts
- Administrative oversight and analytics

## Technical Implementation Notes

### API Endpoints Mapping
Each use case corresponds to specific RESTful API endpoints:
- User Management: `/api/users/*`
- Property Management: `/api/properties/*`
- Booking Management: `/api/bookings/*`
- Payment Processing: `/api/payments/*`
- Reviews: `/api/reviews/*`

### Database Tables
Key entities represented in the use cases:
- Users (Guests, Hosts, Admins)
- Properties
- Bookings
- Payments
- Reviews
- Notifications

### External Integrations
- Payment gateways (Stripe, PayPal)
- Email services (SendGrid)
- OAuth providers (Google, Facebook)
- File storage (AWS S3, Cloudinary)

## Conclusion

This use case diagram provides a comprehensive overview of the Airbnb Clone backend system, ensuring all stakeholder interactions are captured and properly mapped to system functionalities. It serves as a foundation for API development, database design, and system architecture planning.
