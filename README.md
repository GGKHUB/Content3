# 🚗 Car Enthusiasts Social Media Platform

A full-stack social media application built for automobile enthusiasts to share their passion, connect with fellow car lovers, and discover amazing automotive content.

## ✨ Features

- **User Authentication**: Secure login and registration system
- **Profile Management**: Complete user profiles with bio, location, and favorite car brands
- **Profile Pictures**: Upload and manage profile pictures
- **Post Creation**: Share images and captions with the community
- **Social Interactions**: Like and comment on posts
- **Real-time Updates**: Immediate display of new comments and likes
- **Responsive Design**: Works seamlessly on desktop and mobile devices

## 🛠️ Technology Stack

### Backend
- **Node.js** with Express.js
- **Sequelize ORM** for database operations
- **SQLite** database (with SQL Server support)
- **JWT** for authentication
- **Multer** for file uploads
- **bcryptjs** for password hashing

### Frontend
- **Angular 17** with TypeScript
- **Standalone Components** architecture
- **SCSS** for styling
- **RxJS** for reactive programming
- **Angular Router** for navigation

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/car-enthusiasts-social.git
   cd car-enthusiasts-social
   ```

2. **Install dependencies**
   ```bash
   npm run install-all
   ```

3. **Initialize the database**
   ```bash
   npm run init-db
   ```

4. **Start the development servers**
   ```bash
   npm run dev
   ```

This will start:
- Backend server on `http://localhost:5000`
- Frontend application on `http://localhost:4200`

## 📁 Project Structure

```
car-enthusiasts-social/
├── client/                 # Angular frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/ # Angular components
│   │   │   ├── services/   # API services
│   │   │   ├── guards/     # Route guards
│   │   │   └── ...
│   │   └── assets/         # Static assets
│   └── package.json
├── server/                 # Node.js backend
│   ├── models/            # Database models
│   ├── config/            # Configuration files
│   ├── scripts/           # Database scripts
│   └── index.js           # Main server file
├── uploads/               # User uploaded files
├── database.sqlite        # SQLite database
└── package.json           # Root package.json
```

## 🔧 Configuration

### Database Configuration
The application supports both SQLite (default) and SQL Server:

- **SQLite**: Used by default for development
- **SQL Server**: Set environment variable `USE_SQL_SERVER=true`

### Environment Variables
Create a `.env` file in the root directory:
```env
PORT=5000
JWT_SECRET=your-secret-key
USE_SQL_SERVER=false
DB_NAME=CarEnthusiastsDB
DB_USER=sa
DB_PASSWORD=YourPassword123!
DB_HOST=localhost
DB_PORT=1433
```

## 📱 Usage

1. **Register** a new account or **login** with existing credentials
2. **Complete your profile** with personal information and favorite car brand
3. **Upload a profile picture** to personalize your account
4. **Create posts** by uploading images and adding captions
5. **Interact** with the community by liking and commenting on posts
6. **Explore** other users' profiles and their automotive content

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcrypt
- File upload validation
- Input sanitization and validation
- CORS configuration

## 🚀 Deployment

### Backend Deployment
1. Set up a Node.js hosting service (Heroku, DigitalOcean, AWS, etc.)
2. Configure environment variables
3. Set up database (SQLite or SQL Server)
4. Deploy the server code

### Frontend Deployment
1. Build the Angular application: `npm run build`
2. Deploy the `dist/` folder to a static hosting service (Netlify, Vercel, etc.)
3. Update API endpoints in the frontend configuration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Car Enthusiasts Team** - *Initial work*

## 🙏 Acknowledgments

- Thanks to all the car enthusiasts who inspired this platform
- Built with ❤️ for the automotive community