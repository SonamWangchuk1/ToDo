# Todo Web App MVP

A full-stack Todo application built with React, Node.js, Express, MongoDB, and Docker.

## Features

- **JWT Authentication**: Secure user registration, login, and profile management
- **Todo CRUD**: Create, read, update, and delete todos with real-time updates
- **Modern UI**: Clean, responsive design with Tailwind CSS and Framer Motion animations
- **Toast Notifications**: User feedback with react-hot-toast
- **Protected Routes**: Client-side route protection with React Router
- **Mobile Responsive**: Works seamlessly on desktop and mobile devices
- **Docker Support**: Multi-stage Docker builds with docker-compose orchestration
- **Testing**: Comprehensive test coverage with Jest and React Testing Library
- **CI/CD**: GitHub Actions workflow for automated testing and building

## Tech Stack

### Frontend
- React 19 with TypeScript
- Vite for fast development and building
- Tailwind CSS for styling
- React Router for navigation
- Framer Motion for animations
- React Hot Toast for notifications
- Axios for API calls

### Backend
- Node.js with Express
- MongoDB with Mongoose ODM
- JWT for authentication
- bcryptjs for password hashing
- CORS, Helmet, and Morgan for security and logging

### DevOps
- Docker multi-stage builds
- Docker Compose for orchestration
- Nginx for frontend serving and API proxying
- GitHub Actions for CI/CD
- Jest for testing (frontend and backend)

## Quick Start with Docker

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ToDo-1
   ```

2. **Start all services**
   ```bash
   docker-compose up -d
   ```

3. **Access the application**
   - Frontend: http://localhost
   - Backend API: http://localhost:4000
   - MongoDB: localhost:27017

4. **Stop services**
   ```bash
   docker-compose down
   ```

## Development Setup

### Prerequisites
- Node.js 20+
- MongoDB (local or Docker)
- npm or yarn

### Backend Development

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the backend directory:
   ```env
   PORT=4000
   MONGO_URI=mongodb://localhost:27017/todo_app
   JWT_SECRET=your-super-secret-jwt-key
   JWT_EXPIRES_IN=7d
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```

5. **Run tests**
   ```bash
   npm test
   ```

### Frontend Development

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the frontend directory:
   ```env
   VITE_API_URL=http://localhost:4000
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```

5. **Run tests**
   ```bash
   npm test
   ```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get user profile (protected)

### Todos
- `GET /api/todos` - Get all user todos (protected)
- `POST /api/todos` - Create new todo (protected)
- `PUT /api/todos/:id` - Update todo (protected)
- `DELETE /api/todos/:id` - Delete todo (protected)

## Project Structure

```
ToDo-1/
├── backend/
│   ├── src/
│   │   ├── controllers/     # Route handlers
│   │   ├── middleware/      # Auth middleware
│   │   ├── models/         # Mongoose models
│   │   ├── routes/         # Express routes
│   │   └── server.js       # Main server file
│   ├── tests/              # Backend tests
│   ├── Dockerfile          # Backend Docker config
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── context/        # React context providers
│   │   ├── pages/          # Page components
│   │   └── main.tsx        # App entry point
│   ├── tests/              # Frontend tests
│   ├── Dockerfile          # Frontend Docker config
│   ├── nginx.conf          # Nginx configuration
│   └── package.json
├── .github/workflows/      # CI/CD configuration
├── docker-compose.yml      # Docker orchestration
└── README.md
```

## Testing

### Backend Tests
```bash
cd backend
npm test
```

### Frontend Tests
```bash
cd frontend
npm test
```

### Integration Tests
The GitHub Actions workflow includes integration tests that verify the full stack works together.

## Deployment

### Production Environment Variables

**Backend (.env)**
```env
NODE_ENV=production
PORT=4000
MONGO_URI=mongodb://your-mongo-host:27017/todo_app
JWT_SECRET=your-production-jwt-secret
JWT_EXPIRES_IN=7d
```

**Frontend (.env)**
```env
VITE_API_URL=https://your-api-domain.com
```

### Docker Production Deployment

1. **Build and start services**
   ```bash
   docker-compose up -d --build
   ```

2. **View logs**
   ```bash
   docker-compose logs -f
   ```

3. **Scale services (optional)**
   ```bash
   docker-compose up -d --scale backend=3
   ```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

If you encounter any issues or have questions, please open an issue on GitHub.
