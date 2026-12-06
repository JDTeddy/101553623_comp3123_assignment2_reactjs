# COMP 3123 – Assignment 2: Employee Manager (Frontend)

**Student:** Jared-Ian Duldulao (101553623)
**Course:** COMP 3123 – Full Stack Development I, George Brown College

**Full project (with Docker Compose and complete commit history):** https://github.com/JDTeddy/101553623_COMP3123_assignment
**Backend repo:** https://github.com/JDTeddy/101553623_COMP3123_Assignment1

The React app for the Employee Manager. You sign up, log in, and manage **your own** employees: add, view, edit, delete and search them, with a profile picture.

**Backend repo:** https://github.com/YOUR_USERNAME/101553623_COMP3123_Assignment2_backend
**Live app:** (add your Vercel link here)

**Built with:** React 19, Vite, react-router-dom, Axios.

## Pages

| Route | What it does |
|-------|--------------|
| `/signup`, `/login` | Create an account and log in |
| `/employees` | List and search your employees |
| `/employees/add` | Add an employee (with an optional picture) |
| `/employees/:id` | View an employee |
| `/employees/:id/edit` | Edit an employee |

All `/employees` pages need a login. Logged-out visitors are sent to `/login`.

## Run it

You need Node.js 22 and the backend running (see the backend repo).

```bash
cp .env.example .env     # set VITE_API_URL to your backend address
npm install
npm run dev
```

Open http://localhost:5173

| Setting | Meaning |
|---------|---------|
| `VITE_API_URL` | Address of the backend, for example `http://localhost:3000` |

Build for production with `npm run build` (output in `dist/`).

## Run it with Docker

```bash
docker build -t employee-frontend --build-arg VITE_API_URL=http://localhost:3000 .
docker run -p 5173:80 employee-frontend
```

## Sample credentials for marking

These are fake demo values, not real accounts.

| Username | Email | Password |
| --- | --- | --- |
| `alice_01` | `alice@example.com` | `Passw0rdA1` |
| `bob_02` | `bob@example.com` | `Passw0rdB2` |

The database starts empty, so create these accounts first on the Signup page, then log in.