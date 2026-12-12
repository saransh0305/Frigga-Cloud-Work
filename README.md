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

1. **Home Page**

   ![Home Page](screenshots/01-home.jpg)

   - Welcomes visitors with a clear overview of the platform and direct calls to action to get started or sign in.
   - Routes students straight into exploring open hackathon teams or creating a new account.

2. **Login Page**

   ![Login Page](screenshots/02-login.png)

   - Lets returning students sign in with their email and password to start an authenticated JWT session.
   - Redirects signed-in users into their personal workspace and unlocks protected team actions.

3. **User Dashboard**

   ![User Dashboard](screenshots/03-dashboard.png)

   - Displays the logged-in user's profile summary, skills, and quick shortcuts for their next step.
   - Acts as a central hub to jump directly into Browse Teams, My Teams, or Create Team.

4. **Browse Teams Page**

   ![Browse Teams Page](screenshots/04-browse-teams.png)

   - Lets users search hackathons by name or description and filter teams by an exact required skill.
   - Shows open team cards with event dates, current member counts, and links to view details or join.

5. **My Teams Page**

   ![My Teams Page](screenshots/05-my-teams.png)

   - Shows all teams created by the logged-in user so they can edit details or review incoming join requests.
   - Provides a quick **Create Team** action when the user is ready to start their first team.

6. **My Requests Page**

   ![My Requests Page](screenshots/06-my-requests.png)

   - Lists every join request the student has sent along with its live Pending, Accepted, or Rejected status.
   - Includes a refresh button to fetch the latest creator decisions and a shortcut back to Browse Teams.

7. **Create Team Page**

   ![Create Team Page](screenshots/07-create-team.png)

   - Lets authenticated students publish a team with a hackathon name, future date, team size, description, and needed skills.
   - Automatically adds the creator as the first member of the team once the form is submitted.

8. **Admin Moderation Page**

   ![Admin Moderation Page](screenshots/08-admin.png)

   - Gives verified administrators a platform-wide view of all teams, sorted newest first.
   - Allows admins to inspect team details or remove any team cleanly along with its associated join requests.

---

## AI Development Experience (Code0)

- While building this MERN stack app, I used **Code0** as an engineering review partner rather than a simple code generator, keeping full ownership of the design and architecture.
- I used it to trace end-to-end data flow from React components and Axios interceptors through Express middleware down to Mongoose schemas and MongoDB Atlas transactions.
- Cross-checking frontend state against backend route guards with Code0 helped me catch subtle edge cases—like stale auth responses, final-slot race conditions, and inconsistent error shapes—early on.
- It accelerated my debugging and refactoring workflow by turning whole-repo inspections into practical fixes across validation, security checks, and module boundaries.
- Pairing my own MERN development decisions with Code0's codebase-wide audits kept the application modular, reliable, and easy to maintain.

### Specific Tasks Where Code0 Was Used

1. **Architecture & Dependency Mapping**
   - Mapped the complete request path from `React Router` and `AuthProvider` through the shared `/api` Axios client and Vite proxy into the Express backend.
   - Checked how `User`, `Team`, and `JoinRequest` Mongoose models interact so team ownership, member slots, and request states stayed cleanly separated.
   - Verified clear module boundaries across `client/`, `server/`, and `api/handler.js` so local development and prepared Vercel serverless deployment share the exact same Express app.

2. **API & Database Consistency Audit**
   - Reviewed Express route middleware and controller logic to confirm JWT verification, live database role checks, and creator-only permissions were enforced on every protected endpoint.
   - Audited input validation and error handling across controllers to keep HTTP status codes consistent and ensure sensitive fields like `passwordHash` are never exposed.
   - Inspected database writes for final-slot request approvals and team deletion cascades to confirm Mongoose transactions and unique indexes protect data integrity.

3. **Integration Testing & Test Coverage**
   - Traced core user flows—authentication, team creation, skill filtering, join request decisions, and admin moderation—to pinpoint critical frontend-backend integration points for testing.
   - Designed positive, negative, and boundary test cases covering impossible calendar dates, bcrypt's 72-byte password limit, duplicate join requests, and stale 401 token race conditions.
   - Structured both local unit checks and opt-in MongoDB Atlas integration tests using Node's built-in `node:test` runner so regressions are caught reliably.

4. **Code Quality & Maintainability Review**
   - Scanned React pages, custom hooks (`useApiResource`), and backend controllers to spot duplicated logic and tightly coupled helper functions.
   - Standardized form validation, safe navigation redirects, and loading/error/empty UI states so components stay focused and easy to read.
   - Kept frontend linting (`oxlint`) clean and preserved a clear separation of concerns across `components/`, `services/`, `routes/`, `controllers/`, and `models/`.
