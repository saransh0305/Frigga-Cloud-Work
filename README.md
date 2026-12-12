# Hackathon Team Finder

Hackathon Team Finder is a MERN stack web application that helps students find teammates for hackathons based on skills and interests.

Students can create teams, search for open teams, send join requests, and track whether their requests were accepted or rejected.

---

## Features and Functionality

- **User Accounts & Security**
  - Register, log in, stay signed in with JWT, and log out.
  - Passwords are hashed using `bcryptjs`.
- **Public Team Discovery**
  - Anyone can browse teams, search by hackathon name or description, filter by required skills, and move across pages.
  - View full team details including creator, current members, required skills, hackathon date, and team size.
- **Team Management (For Creators)**
  - Signed-in users can create new teams with a future date, description, needed skills, and max size.
  - Team creators can edit or delete their own teams from the **My Teams** page.
- **Join Requests & Tracking**
  - Students can send a join request with a short intro message.
  - Duplicate requests to the same team are blocked automatically.
  - Creators can accept or reject requests, with database transactions protecting the last open team spot.
  - Requesters can track **Pending**, **Accepted**, or **Rejected** status in **My Requests**.
- **Admin Moderation**
  - Admins have a dedicated `/admin` view to review all teams and remove any team (along with its join requests).

---

## Technologies Used

- **Frontend:** React 19, Vite, React Router, Axios, plain CSS
- **Backend:** Node.js, Express 5 (JavaScript / CommonJS)
- **Database:** MongoDB Atlas with Mongoose
- **Authentication & Config:** `bcryptjs`, `jsonwebtoken` (JWT), `dotenv`, `cors`
- **Dev & Testing Tools:** `nodemon`, `oxlint`, Node's built-in test runner (`node:test`)
- **Deployment Config:** Prepared for single-project Vercel hosting (`vercel.json` + `api/handler.js`)

---

## Application Architecture

The app follows a clean 3-tier MERN structure:

![Application Architecture](assets/architecture.jpg)

- **Frontend (`client/`):** A React single-page app that sends all API calls through one shared Axios client (`/api`). During local development, Vite (port `5173`) forwards `/api` calls to Express (port `5001`).
- **Backend (`server/`):** Express handles input checks, JWT authentication, creator/admin permissions, and database queries. The browser never connects directly to MongoDB Atlas.
- **Database Models (`server/models/`):**
  - `User` — stores account details, hashed password, skills, and role (`user` or `admin`).
  - `Team` — stores hackathon info, needed skills, max size, creator, and members.
  - `JoinRequest` — links a student to a team with a message and status (`pending`, `accepted`, `rejected`).
- **Serverless Entry (`api/handler.js`):** Exports the Express app so Vercel can run it alongside the built frontend (`client/dist/`).

---

## Setup and Installation (Step-by-Step Walkthrough)

Follow these steps in order to set up and start the project on your machine.

### Prerequisites

- **Node.js** (Node.js 24 LTS recommended) and **npm**
- A **MongoDB Atlas** database connection URI (with your IP allowed in Atlas Network Access)

### Step 1: Clone the repository

```bash
git clone https://github.com/saransh0305/Frigga-Cloud-Work.git
cd Frigga-Cloud-Work
```

- `git clone ...` downloads a local copy of the project from GitHub.
- `cd Frigga-Cloud-Work` moves your terminal into the project folder.

### Step 2: Install backend and frontend packages

```bash
npm --prefix server ci
npm --prefix client ci
```

- `npm --prefix server ci` installs the exact locked backend dependencies inside `server/`.
- `npm --prefix client ci` installs the exact locked frontend dependencies inside `client/`.

### Step 3: Set up your environment file

```bash
cp -n server/.env.example server/.env
```

- `cp -n` copies the safe template to `server/.env` without overwriting an existing file.
- Open `server/.env` and fill in your private values:

| Variable | What it does | Value to set |
| --- | --- | --- |
| `MONGO_URI` | Connects the backend to MongoDB Atlas | Your Atlas connection URI |
| `JWT_SECRET` | Signs and verifies login tokens | A random secret (at least 32 characters) |
| `PORT` | Port where Express listens locally | `5001` (matches the Vite proxy) |

> Keep `server/.env` private. It is already listed in `.gitignore` so secrets are never pushed to GitHub.

### Step 4: Start the backend server

Open your **first terminal** at the project root and run:

```bash
npm --prefix server run dev
```

- Starts the Express API using `nodemon` on `http://localhost:5001` and connects to MongoDB Atlas.
- Automatically restarts the server whenever you edit backend files.

### Step 5: Start the frontend app

Open a **second terminal** at the project root and run:

```bash
npm --prefix client run dev
```

- Starts the React + Vite development server on `http://localhost:5173`.
- Proxies all `/api` calls to `http://localhost:5001` so frontend and backend work together smoothly.

### Step 6: Open and verify the app

- Open **http://localhost:5173** in your browser.
- Optional: Run a quick health check on the backend API:

```bash
curl -i http://localhost:5001/api/health
```

- Sends a test request to the backend and confirms it returns `200 OK` with `{"status":"ok","app":"Hackathon Team Finder"}`.

---

## Instructions to Run, Build, and Test

### Normal local run

- **Backend (production style):**
  ```bash
  npm --prefix server start
  ```
  Runs the Express server directly with `node index.js` (no auto-restart watcher).

- **Frontend preview of production build:**
  ```bash
  npm --prefix client run build
  npm --prefix client run preview
  ```
  `build` compiles optimized static files into `client/dist/`, and `preview` serves that built app locally.

### Code quality & automated checks

- **Lint frontend code:**
  ```bash
  npm --prefix client run lint
  ```
  Runs Oxlint across React source files to catch syntax issues and common bugs.

- **Run frontend tests:**
  ```bash
  node --test client/tests/audit.test.js
  ```
  Checks API token handling, route guards, form validation, and component rendering using Node's built-in test runner.

- **Run backend unit tests (no database needed):**
  ```bash
  node --test server/tests/audit.test.js
  ```
  Runs standalone backend validation checks and skips live Atlas tests by default.

- **Run full backend tests against MongoDB Atlas:**
  ```bash
  RUN_ATLAS_TESTS=1 node --test server/tests/audit.test.js
  ```
  Creates temporary test records in your configured Atlas database, tests auth/teams/requests/admin flows, and cleans up afterward.

---

## Screenshots and Short Demonstration

### Quick App Walkthrough

1. **Register** a new student account on `/register` with your name, email, password, and skills.
2. **Log in** on `/login` to open your personal workspace on `/dashboard`.
3. **Create a Team** on `/teams/new` by adding a hackathon name, future date, description, needed skills, and max size.
4. **Browse Teams** on `/teams` to search or filter teams by skill and open any team card to send a join request.
5. **Manage Requests** in **My Teams** (`/my-teams`) to accept or reject incoming requests, or track sent requests in **My Requests** (`/my-requests`).

### Screenshots

> Add your 5 screenshots inside `screenshots/` and uncomment the image paths below.

1. **Register Page**
   <!-- ![Register Page](screenshots/01-register.png) -->
   - New students can create an account by entering their name, email, password, and skills.
   - All newly registered accounts start with the standard `user` role.

2. **Login Page**
   <!-- ![Login Page](screenshots/02-login.png) -->
   - Existing users sign in with their email and password to receive a JWT session token.
   - Logging in unlocks protected pages like Dashboard, Create Team, and My Requests.

3. **User Dashboard**
   <!-- ![Dashboard](screenshots/03-dashboard.png) -->
   - Displays a quick starting workspace for signed-in users after login.
   - Gives fast navigation to create teams, browse open teams, and check requests.

4. **Create Team Page**
   <!-- ![Create Team](screenshots/04-create-team.png) -->
   - Lets authenticated students publish a team with hackathon details, required skills, and team capacity.
   - The creator is automatically added as the first member of the team.

5. **Browse Teams Page**
   <!-- ![Browse Teams](screenshots/05-browse-teams.png) -->
   - Public discovery view where anyone can search teams by keyword or filter by an exact skill.
   - Each card shows team capacity, skills needed, and a link to view full details.

---

## AI Development Experience (Code0)

- I used **Code0** as an AI coding assistant to understand, audit, and improve this MERN codebase faster and more accurately.
- Instead of guessing how modules were connected, Code0 read the full frontend and backend together and gave clear, actionable feedback.
- It helped spot hidden edge cases, tighten API and database checks, and improve overall code cleanliness without changing working features unnecessarily.

### Specific Tasks Where Code0 Was Used

1. **Architecture & Dependency Mapping**
   - Used Code0 to analyze the MERN application architecture and map frontend-backend interactions.
   - Identified clear dependencies between React components, Express APIs, and MongoDB models.

2. **API & Database Consistency Audit**
   - Used Code0 to review backend API structures, request validations, database schemas, and error handling.
   - Helped catch potential inconsistencies in data operations across routes and controllers.

3. **Integration Testing & Test Coverage**
   - Used Code0 to identify critical application workflows and analyze frontend-backend integration points.
   - Suggested positive, negative, and edge-case test scenarios for stronger coverage.

4. **Code Quality & Maintainability Review**
   - Used Code0 to spot code duplication, tightly coupled modules, and inconsistent coding patterns.
   - Highlighted practical ways to improve code readability and long-term maintainability.
