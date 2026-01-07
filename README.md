# College Connect - Backend API

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)

A robust backend API for College Connect - a social community platform designed for college students to share knowledge, connect with peers, access courses, and collaborate on educational content.

## Features

- **User Authentication & Authorization**
  - JWT-based authentication
  - Passport.js local strategy
  - Secure password hashing with bcrypt
  - Session management

- **User Management**
  - User registration and login
  - Profile creation and updates
  - User session tracking

- **Course Management**
  - Create and manage courses
  - Course listings with detailed information
  - Individual course pages
  - Course ratings and reviews

- **Social Features**
  - Create and share posts
  - Comment on posts
  - Community engagement

- **Media Management**
  - Image upload via Cloudinary
  - Multer middleware for file handling
  - Optimized cloud storage

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB with Mongoose ODM
- **Authentication:** Passport.js + JWT
- **Cloud Storage:** Cloudinary
- **File Upload:** Multer
- **Security:** Helmet, CORS, bcrypt
- **Validation:** Express-validator

## Prerequisites

Before running this project, make sure you have:

- Node.js (v14 or higher)
- npm or yarn
- MongoDB instance (local or cloud)
- Cloudinary account

## Installation

1. Clone the repository
```bash
git clone https://github.com/Dev-HNY/college-connect.git
cd college-connect
```

2. Install dependencies
```bash
npm install
```

3. Set up environment variables (see `.env.example`)
```bash
cp .env.example .env
```

4. Configure your `.env` file with the required credentials

5. Start the development server
```bash
npm start
```

The server will run on `http://localhost:5000` (or your configured PORT)

## Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
SESSION_SECRET=your_session_secret
```

See `.env.example` for more details.

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user

### Users
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile

### Courses
- `GET /api/courses` - Get all courses
- `GET /api/courses/:id` - Get single course
- `POST /api/courses` - Create new course (authenticated)
- `PUT /api/courses/:id` - Update course (authenticated)
- `DELETE /api/courses/:id` - Delete course (authenticated)
- `POST /api/courses/:id/rate` - Rate a course

### Posts
- `GET /api/posts` - Get all posts
- `GET /api/posts/:id` - Get single post
- `POST /api/posts` - Create new post (authenticated)
- `PUT /api/posts/:id` - Update post (authenticated)
- `DELETE /api/posts/:id` - Delete post (authenticated)

### Comments
- `POST /api/posts/:id/comments` - Add comment to post
- `DELETE /api/comments/:id` - Delete comment

## Project Structure

```
college-connect/
├── config/           # Configuration files
├── controllers/      # Route controllers
├── models/          # Mongoose models
├── routes/          # API routes
├── middleware/      # Custom middleware
├── utils/           # Utility functions
├── uploads/         # Temporary file uploads
├── .env.example     # Environment variables template
├── .gitignore       # Git ignore rules
├── package.json     # Dependencies
└── server.js        # Application entry point
```

## Database Models

- **User:** User accounts with authentication details
- **Course:** Course information and metadata
- **Post:** User-generated posts
- **Comment:** Comments on posts
- **Rating:** Course ratings by users

## Security Features

- Password encryption with bcrypt
- JWT token-based authentication
- CORS protection
- Helmet.js for HTTP headers security
- Input validation and sanitization
- Protected routes with authentication middleware

## Frontend Repository

This backend works with the [College Connect Frontend](https://github.com/Dev-HNY/college-connect-frontend)

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Author

**Dev-HNY**

## Support

For issues and questions, please open an issue on GitHub.