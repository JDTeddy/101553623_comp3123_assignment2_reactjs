# COMP 3123 – Assignment 2: Employee Manager (Frontend)

**Student:** Jared-Ian Duldulao (101553623)  
**Course:** COMP 3123 – Full Stack Development I, George Brown College

## Links

- **Backend repo:** https://github.com/JDTeddy/101553623_COMP3123_Assignment1
- **Full project (with Docker Compose and complete commit history):** https://github.com/JDTeddy/101553623_COMP3123_assignment

## Project

This is the website part of the Employee Manager. You sign up, log in, and manage **your own** employees: add, view, edit, delete and search them, with a profile picture. Other users can't see your employees.

**Built with:** React, Vite, react-router-dom, Axios.

**How it fits together:**

```
Browser (this React app)  -->  Backend API  -->  MongoDB
```

The website only talks to the backend. The backend is the only thing that talks to the database.

**Main folders (in `src/`):**

- `pages/` – the screens (login, signup, list, add, details, edit)
- `components/` – reusable parts (navbar, forms, route guards)
- `api/` – the code that calls the backend
- `context/` – login session and pop-up messages

## Installation and Running

1. Clone this repository.
2. Copy the settings file: `cp .env.example .env`
3. Install and start (needs Node.js 22 and the backend running):
   ```bash
   npm install
   npm run dev
   ```
4. Open http://localhost:5173
5. To run everything together with Docker, use `docker compose up --build` in the full-project repo.
6. API tests (Postman) are in the backend repo.

## Configuration

| Variable | What it is |
|----------|------------|
| `VITE_API_URL` | The backend address, for example `http://localhost:3000` |

This is public, so never put a secret in it.

## API

The app calls these backend endpoints (all start with `/api/v1`):

| Method | Endpoint | What it does |
|--------|----------|--------------|
| POST | `/user/signup` | Create an account |
| POST | `/user/login` | Log in and get a token |
| GET | `/emp/employees` | List your employees |
| GET | `/emp/employees/search?department=&position=` | Search (the backend does the search) |
| GET | `/emp/employees/:id` | View one employee |
| POST | `/emp/employees` | Add an employee, with an optional picture |
| PUT | `/emp/employees/:id` | Edit an employee, with an optional new picture |
| DELETE | `/emp/employees?eid=` | Delete an employee |

## Authentication and Authorization

- You log in and the backend gives the app a token (JWT).
- The app saves the token in the browser's `localStorage` (key: `token`), so you stay logged in after a refresh.
- Every request automatically sends the token in the `Authorization: Bearer` header.
- If the token is invalid or expired, you're sent to the login page with a message.
- The backend only lets you open your own employees. Someone else's returns a "no permission" message (403).

## Security

- Pages that need a login send logged-out visitors to `/login`.
- Forms check your input (for example, passwords need 8 or more characters with an uppercase letter, a lowercase letter and a number). The backend checks again.
- Pictures must be JPEG, PNG or WebP and under 2 MB.
- No secrets are stored in this app. Password hashing, Helmet, rate limiting and CORS are done by the backend.

## Frontend

- **Public pages:** `/signup`, `/login`
- **Pages that need a login:** `/employees`, `/employees/add`, `/employees/:id`, `/employees/:id/edit`
- **Anything else:** a "Not Found" page
- **Login state:** kept in `AuthContext`. Messages use `ToastContext`.
- **Axios:** one shared client with the backend address and a rule that adds the token to every request.

## Logging and Health Check

This app has no server logs. The backend keeps the logs and has the health check at `<backend URL>/health`.

## Sample credentials for marking

Fake demo accounts, not real ones:

| Username | Email | Password |
| --- | --- | --- |
| `alice_01` | `alice@example.com` | `Passw0rdA1` |
| `bob_02` | `bob@example.com` | `Passw0rdB2` |

The database starts empty, so sign up with these first, then log in.

## Known Limitations

- The token is kept in `localStorage`, which is simple but not the most secure option.
- There's no "stay logged in" refresh. When the token expires, you log in again.
- Free hosting can be slow on the first load.