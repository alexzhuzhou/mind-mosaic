
# Mind Mosaic Frontend

This is the frontend for Mind Mosaic, a journaling and emotional wellness platform powered by AI. Built with Next.js and Material UI, it provides a modern, responsive interface for users to log their moods, reflect, and interact with the Momo AI therapist.

---

## Features

- Multi-step journaling form with mood selection and impact factors
- Real-time emotional feedback and analysis from Gemini LLM
- Mood tracking graphs (recent and predicted)
- Chat interface with Momo, the AI therapist
- Auth0 authentication and session management
- Themed UI with Material UI and custom fonts

---

## Getting Started

1. **Install dependencies:**
	```bash
	npm install
	```

2. **Configure environment:**
	- Copy `.env.sample` to `.env` and set `NEXT_PUBLIC_BACKEND` to your backend URL.

3. **Run the development server:**
	```bash
	npm run dev
	```

4. **Open the app:**
	- Visit [http://localhost:3000](http://localhost:3000)

---

## Project Structure

- `src/pages/` - Main pages (home, add-entry, momo chat, etc.)
- `src/components/` - UI components (buttons, graphs, feedback messages)
- `src/contexts/` - Global state providers (snackbar, dialog)
- `src/layouts/` - Main layout wrapper
- `src/themes/` - Custom Material UI theme
- `src/configs/` - Environment config
- `public/` - Static assets (icons, images)

---

## Environment Variables

- `NEXT_PUBLIC_BACKEND` - URL of the backend API

---

## Development Notes

- Uses Material UI for styling and theming
- All API calls use Axios and are configured to use the backend URL from environment
- AuthGuard wrapper ensures protected routes
- Custom snackbar and dialog providers for global feedback

---

## License

This project is licensed under the ISC License. See `package.json` for details.

---

## Acknowledgements

- HackDavis 2025
- Google Gemini LLM
- Auth0
- Material UI
- Next.js
