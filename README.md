# React MongoDB CRUD Application

A full-stack web application demonstrating CRUD operations using React.js frontend, Node.js backend, and MongoDB database.

## Features

- **React Frontend**: Modern React.js with hooks and functional components
- **Node.js Backend**: Express.js RESTful API server
- **MongoDB Database**: NoSQL database with Mongoose ODM
- **Full CRUD Operations**: Create, Read, Update, Delete functionality
- **Responsive Design**: Mobile-friendly user interface
- **Real-time Updates**: Dynamic content updates without page refresh

## Technology Stack

### Frontend
- React.js 18+
- React Hooks (useState, useEffect)
- Axios for HTTP requests
- CSS3 with responsive design
- ES6+ JavaScript

### Backend
- Node.js
- Express.js
- Mongoose (MongoDB ODM)
- CORS enabled
- RESTful API architecture

### Database
- MongoDB
- Collections with schema validation
- Indexing for performance

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn package manager

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd project-react-web-javascript_mongodb-crud
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Configure MongoDB**
   - Update connection string in `backend/config/database.js`
   - Ensure MongoDB is running locally or use MongoDB Atlas

5. **Start the application**
   ```bash
   # Start backend server (port 5000)
   cd backend
   npm start

   # Start frontend server (port 3000)
   cd ../frontend
   npm start
   ```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/items` | Get all items |
| GET | `/api/items/:id` | Get item by ID |
| POST | `/api/items` | Create new item |
| PUT | `/api/items/:id` | Update item by ID |
| DELETE | `/api/items/:id` | Delete item by ID |

## Project Structure

```
project-react-web-javascript_mongodb-crud/
├── backend/
│   ├── models/          # Mongoose schemas
│   ├── routes/          # Express routes
│   ├── controllers/     # Route controllers
│   ├── config/          # Database configuration
│   └── server.js        # Main server file
├── frontend/
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── services/    # API service functions
│   │   ├── hooks/       # Custom React hooks
│   │   └── App.js       # Main App component
│   └── public/          # Static assets
└── README.md
```

## Usage

1. **Create**: Use the form to add new items to the database
2. **Read**: View all items in a responsive list/table format
3. **Update**: Click edit button to modify existing items
4. **Delete**: Remove items with confirmation dialog

## Features in Detail

### React Components
- Reusable component architecture
- State management with React hooks
- Form validation and error handling
- Loading states and user feedback

### Backend API
- Express middleware for parsing and CORS
- Mongoose models with validation
- Error handling and status codes
- RESTful routing conventions

### Database Operations
- Efficient MongoDB queries
- Data validation and sanitization
- Connection pooling and optimization
- Error handling for database operations

## Development

### Available Scripts
- `npm start` - Start development server
- `npm build` - Build for production
- `npm test` - Run test suite
- `npm run dev` - Start with nodemon (backend)

### Environment Variables
Create `.env` file in backend directory:
```
MONGODB_URI=mongodb://localhost:27017/your-database
PORT=5000
NODE_ENV=development
```

## Author
Antonio Escalante <antonbronnfjell@outlook.com>

## License
Educational project demonstrating full-stack web development with React and MongoDB.