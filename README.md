# WanderLust 🌍

WanderLust is a full-stack travel accommodation and listing platform inspired by Airbnb. Users can explore destinations, create listings, upload images, leave reviews, and manage their travel properties through a secure and user-friendly interface.

## 🚀 Features

- User Authentication & Authorization
  - Sign Up, Login, Logout
  - Secure authentication using Passport.js
  - Session-based login management

- Property Listings
  - Create, Read, Update, Delete (CRUD) listings
  - Upload property images using Cloudinary
  - View detailed listing information

- Reviews & Ratings
  - Add reviews to listings
  - Delete own reviews
  - Review validation using Joi

- Authorization & Security
  - Protected routes
  - Owner-only listing modifications
  - Review author verification
  - Session management with MongoDB Store

- User Experience
  - Flash messages for notifications
  - Responsive UI using Bootstrap
  - Dynamic EJS templates

---

## 🛠️ Tech Stack

### Frontend
- EJS
- Bootstrap
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

### Authentication
- Passport.js
- Passport-Local
- Passport-Local-Mongoose

### Cloud Services
- Cloudinary (Image Storage)

### Validation & Utilities
- Joi
- Connect-Flash
- Express-Session
- Connect-Mongo

---

##  Project Structure

```bash
WanderLust/
│
├── controllers/
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── models/
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── routes/
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── views/
│   ├── listings/
│   ├── users/
│   ├── includes/
│   └── layouts/
│
├── public/
│   ├── css/
│   └── js/
│
├── middleware.js
├── schema.js
├── cloudConfig.js
├── app.js
└── package.json
```
