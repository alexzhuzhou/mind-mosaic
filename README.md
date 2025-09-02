# Mind Mosaic

Mind Mosaic is a full-stack journaling and emotional wellness platform powered by AI. It helps users track their moods, reflect on their thoughts, and receive compassionate feedback and analysis from an AI therapist. The project consists of a Next.js frontend and an Express/MongoDB backend, with integration to Google's Gemini LLM for emotional analysis and chat.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Technologies Used](#technologies-used)
- [Setup & Installation](#setup--installation)
  - [Backend](#backend)
  - [Frontend](#frontend)
- [Environment Variables](#environment-variables)
- [API Overview](#api-overview)
- [Frontend Overview](#frontend-overview)
- [Development Notes](#development-notes)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- **Journaling:** Users can log daily entries, select mood, and note impacting factors.
- **AI Feedback:** Each entry receives empathetic feedback and a therapeutic analysis from Gemini LLM.
- **Mood Tracking:** Visual graphs of recent and predicted moods.
- **Chat with Momo:** Conversational AI therapist (Momo) provides support based on user's emotional history.
- **Authentication:** Auth0 integration for secure user sessions.
- **Data Storage:** MongoDB for journal entries, Redis for session management.
- **Responsive UI:** Modern, themed interface using Material UI.

---

## Architecture

- **Frontend:** Next.js (React), Material UI, Axios for API calls.
- **Backend:** Express.js, MongoDB (Mongoose), Redis, Socket.IO (for future real-time features), Auth0 for authentication, Gemini LLM for AI analysis.
- **Communication:** RESTful API between frontend and backend.

---

## Technologies Used

- **Frontend:** Next.js, React, Material UI, Axios
- **Backend:** Express.js, Mongoose, Redis, Socket.IO, Auth0, Google Gemini LLM
- **Dev Tools:** Nodemon, dotenv, cross-env

---

## Setup & Installation

### Backend

1. **Install dependencies:**
   ```bash
   cd backend
   npm install
   ```

2. **Configure environment:**
   - Copy `.env.sample` to `.env` and fill in all required values (see [Environment Variables](#environment-variables)).
   - Ensure you have a running MongoDB instance and Redis server.

3. **Start the backend server:**
   ```bash
   npm run dev
   # or for Windows
   npm run windows-dev
   ```

### Frontend

1. **Install dependencies:**
   ```bash
   cd frontend
   npm install
   ```

2. **Configure environment:**
   - Copy `.env.sample` to `.env` and set `NEXT_PUBLIC_BACKEND` to your backend URL.

3. **Start the frontend server:**
   ```bash
   npm run dev
   ```

4. **Access the app:**
   - Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Environment Variables

### Backend (`backend/.env`)

- `CORS_ORIGIN` - Allowed origins for CORS (comma-separated)
- `PORT` - Backend server port (default: 3020)
- `ROOT_DOMAIN` - Root domain for cookies
- `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` - Redis connection
- `MONGO_URI` - MongoDB connection string
- `NEXT_PUBLIC_GEMINI_API_KEY` - Gemini LLM API key
- `AUTH0_CLIENT_ID`, `AUTH0_CLIENT_SECRET`, `AUTH0_ISSUER_BASE_URL`, `AUTH0_BASE_URL`, `AUTH0_SECRET` - Auth0 credentials
- `PASSPORT_SECRET` - Session secret

### Frontend (`frontend/.env`)

- `NEXT_PUBLIC_BACKEND` - URL of the backend API

---

## API Overview

### Journal

- `POST /api/journal`  
  Create a new journal entry.  
  **Body:** `{ emotion, impactFactor, journal }`  
  **Returns:** Entry with AI feedback, analysis, and emotion score.

- `GET /api/journal/summary`  
  Get recent emotion scores for graphing.

- `GET /api/journal/analysis-summary`  
  Get a summary of recent analyses (AI-generated).

- `GET /api/journal/predict`  
  Get AI-predicted emotion scores for the next two days.

### Chat

- `POST /api/chat`  
  Chat with Momo, the AI therapist.  
  **Body:** `{ message }`  
  **Returns:** `{ reply }`

### Auth

- `GET /api/me`  
  Check if the user is authenticated.

---

## Frontend Overview

- **Home Page:** Shows greeting, emotional feedback, mood graph, and quick actions.
- **Add Entry:** Multi-step form for mood, factors, and journal text. Submits to backend and displays feedback.
- **Momo Chat:** Conversational interface with Momo, leveraging user's emotional history.
- **UI Components:** Themed with Material UI, includes snackbars, dialogs, and custom layouts.

---

## Development Notes

- Temporary files can be placed in `/src/dev-test/` (gitignored).
- The backend uses artificial delays in development mode for realistic network simulation.
- All session and authentication logic is handled via Auth0 and Redis.
- The project is modular, with clear separation of controllers, models, services, and routes.

---

## Contributing

1. Fork the repository.
2. Create a new branch for your feature or bugfix.
3. Make your changes and add tests if applicable.
4. Submit a pull request with a clear description.

---

## License

This project is licensed under the ISC License. See `package.json` for details.

---

## Acknowledgements

- HackDavis 2025
- Google Gemini LLM
- Auth0
- Material UI
- Next.js & Express.js

---

If you have any questions or need help, please open an issue or contact the maintainers.
