# Message Board App

A small Express + MongoDB message board with local email/password authentication. Logged-in users can post messages, upvote/downvote, and delete them.

**Demo Link**: https://savage-auth-gvl3.onrender.com/profile


<img width="1227" height="699" alt="Screenshot 2026-12-06 at 2 39 55 AM" src="https://github.com/user-attachments/assets/a2b801b5-ec5c-4a26-88c8-4a6618c76d09" />

## Tech Stack

Node.js · Express · EJS · MongoDB (Mongoose for users, native driver for messages) · Passport (`passport-local`) · `bcrypt-nodejs` · `express-session` · `connect-flash`

## Project Structure

```
├── server.js               # Entry point: Express setup, Mongo connection, middleware
├── app/
│   ├── routes.js           # All routes (pages, messages API, auth)
│   └── models/user.js      # User schema + password hashing
├── config/
│   ├── database.js         # Exports Mongo connection URL
│   └── passport.js         # Local signup/login strategies
├── public/
│   ├── main.js             # Client-side vote/delete handlers
│   └── style.css
└── views/                  # EJS: index, login, signup, profile
```

## Setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure the database** — in `config/database.js`:
   ```js
   module.exports = { url: process.env.MONGODB_URI }
   ```

3. **Create a `.env` file**
   ```env
   PORT=8080
   MONGODB_URI=mongodb://localhost:27017/message-board
   ```

4. **Run the app**
   ```bash
   node server.js
   ```

5. Open [http://localhost:8080](http://localhost:8080), sign up at `/signup`, and start posting.

## Routes

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/` | — | Home page |
| GET | `/profile` | ✅ | Message board |
| GET | `/logout` | — | Log out |
| GET | `/login` | — | Login form |
| POST | `/login` | — | Process login |
| GET | `/signup` | — | Signup form |
| POST | `/signup` | — | Process signup |
| GET | `/unlink/local` | ✅ | Remove local credentials |
| POST | `/messages` | — | Create message |
| PUT | `/messages` | — | Upvote |
| PUT | `/down` | — | Downvote |
| DELETE | `/messages` | — | Delete message |

Message board routes are called via `fetch` from `public/main.js`.
