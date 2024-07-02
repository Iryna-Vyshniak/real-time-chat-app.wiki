# Installation

## Prerequisites

- Node.js
- npm
- MongoDB

## Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/Iryna-Vyshniak/real-time-chat-app.git
   cd real-time-chat-app

2. Install dependencies
   ```bash
   cd backend
   npm install
   cd ../frontend
   npm install

3. Create a .env file in the backend directory with the necessary environment variables.
   MONGO_URI=your_mongo_uri
   JWT_SECRET=your_jwt_secret
   CLOUDINARY_NAME=your_cloudinary_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret

4. Start the development server:
   ```bash
   cd backend
   npm run dev
   cd ../frontend
   npm start

5. Open your browser and navigate to http://localhost:3000




