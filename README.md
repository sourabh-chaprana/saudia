# PassengerManager - Full-Stack CRUD Application

A complete full-stack application for managing passenger information with secure edit link sharing functionality.

## Overview

PassengerManager is built with:
- **Frontend**: React + Vite + Redux Toolkit + Tailwind CSS
- **Backend**: Node.js + Express + MongoDB + Mongoose
- **Features**: Full CRUD operations, JWT-based edit links with 15-minute expiry

## Project Structure

```
saudiaAionos/
├── backend/              # Express API server
│   ├── Common/          # Mongoose models
│   ├── Controllers/     # Route controllers
│   ├── Routes/          # Express routes
│   ├── server.js        # Express server setup
│   └── package.json
│
└── saudiaAionos/        # React frontend
    ├── src/
    │   ├── pages/       # React components
    │   ├── store/       # Redux store
    │   ├── thunk/       # Redux thunks & slices
    │   └── utils/       # Utility functions
    └── package.json
```

## Quick Start

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/passenger-manager
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
```

4. Start MongoDB (if using local):
```bash
mongod
```

5. Run the backend:
```bash
npm run dev
```

Backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd saudiaAionos
```

2. Install dependencies:
```bash
npm install
```

3. (Optional) Create `.env` file for custom API URL:
```env
VITE_API_URL=http://localhost:5000/api
```

4. Run the frontend:
```bash
npm run dev
```

Frontend will run on `http://localhost:5173`

## Features

### Core Features

1. **Passenger Management**
   - Create, Read, Update, Delete operations
   - View all passengers in a responsive table
   - Form validation for required fields

2. **Edit Link Generation**
   - Generate secure, time-limited edit links
   - Links expire after 15 minutes
   - Copy-to-clipboard functionality
   - Token-based authentication

3. **User Interface**
   - Responsive design with Tailwind CSS
   - Modern, clean UI
   - Error handling and loading states
   - Toast notifications for actions

## API Endpoints

### Passengers
- `GET /api/passengers` - List all passengers
- `GET /api/passengers/:id` - Get single passenger
- `POST /api/passengers` - Create passenger
- `PUT /api/passengers/:id` - Update passenger
- `DELETE /api/passengers/:id` - Delete passenger

### Edit Links
- `POST /api/passengers/:id/generate-link` - Generate edit link
- `GET /api/passengers/validate-link/:token` - Validate link

## Environment Variables

### Backend (.env)
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/passenger-manager
JWT_SECRET=your-secret-key-here
```

### Frontend (.env)
```env
VITE_API_URL=http://localhost:5000/api
```

## Technology Stack

### Frontend
- React 19
- Vite
- Redux Toolkit
- React Router DOM
- Axios
- Tailwind CSS

### Backend
- Node.js
- Express
- MongoDB
- Mongoose
- JWT (jsonwebtoken)
- CORS
- dotenv

## Database Schema

```javascript
{
  name: String (required),
  email: String (required, validated),
  phone: String (required),
  seatNumber: String (required),
  notes: String (optional),
  createdAt: Date,
  updatedAt: Date
}
```

## Security Features

- JWT token signing with secret
- Token expiry (15 minutes)
- Input validation
- Error handling
- CORS configuration

## Development

### Running in Development

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd saudiaAionos
npm run dev
```

### Building for Production

**Backend:**
```bash
cd backend
npm start
```

**Frontend:**
```bash
cd saudiaAionos
npm run build
npm run preview
```

## Testing

### Manual Testing Steps

1. **Create Passenger**
   - Navigate to `/add`
   - Fill form and submit
   - Verify passenger appears in list

2. **Edit Passenger (Direct)**
   - Click "Edit" on a passenger
   - Modify fields and save
   - Verify changes appear

3. **Generate Edit Link**
   - Click "Generate Link"
   - Copy the link
   - Open link in new tab/browser
   - Verify edit form loads

4. **Test Token Expiry**
   - Generate a link
   - Wait 15 minutes (or modify token manually)
   - Try to access link
   - Verify "Link expired" message

5. **Delete Passenger**
   - Click "Delete"
   - Confirm deletion
   - Verify passenger removed from list

## Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running
- Check connection string in `.env`
- Verify MongoDB port (default: 27017)

### CORS Errors
- Check backend CORS configuration
- Verify frontend API URL matches backend

### Port Conflicts
- Change PORT in backend `.env`
- Change Vite port: `npm run dev -- --port 3000`

## License

ISC

## Support

For issues or questions, please check the individual README files:
- Backend: `backend/README.md`
- Frontend: `saudiaAionos/README.md`

