# instagram

Instagram-inspired social app with a feed of posts, likes, image uploads, and live updates.

The repository has two apps:

| Folder | What it is | Stack | Deployed to |
| --- | --- | --- | --- |
| [`backend/`](backend/README.md) | REST API + real-time events | Node.js, Express 5, Mongoose 9, Socket.IO, Multer, Sharp, Cloudinary | [Render](https://render.com) |
| [`frontend/`](frontend/README.md) | Web client | React 17, Vite 8, React Router 5, Socket.IO Client | GitHub Pages |

```text
frontend (React) ──HTTP──▶ backend (Express) ──▶ MongoDB      (posts)
        ▲                        │          └──▶ Cloudinary   (images)
        └──── Socket.IO events ──┘
```

## Running locally

You need Node.js 20+ and a MongoDB instance. Run the backend and the frontend in two terminals.

### 1. MongoDB

On macOS, install it with Homebrew:

```bash
brew tap mongodb/brew
brew trust mongodb/brew   # newer Homebrew versions refuse untrusted taps
brew install mongodb-community
brew services start mongodb-community
```

This serves MongoDB at `mongodb://localhost:27017` and starts it again on login. Check it with `brew services list | grep mongo` (status `started`).

Alternatives:

- **Docker**: `cd backend && docker compose up -d` starts a `mongo:7` container on the same port (see [`backend/docker-compose.yml`](backend/docker-compose.yml)).
- **MongoDB Atlas**: use your Atlas connection string as `MONGO_URL` in the next step.

### 2. Backend

```bash
cd backend
cp .env.example .env
npm install
npm run dev
```

Fill in `backend/.env`:

| Variable | Description |
| --- | --- |
| `MONGO_URL` | MongoDB connection string. Locally: `mongodb://localhost:27017/instagram` |
| `PORT` | API port. Defaults to `3333` |
| `CLOUDINARY_CLOUD_NAME` | From the [Cloudinary console](https://cloudinary.com/console) |
| `CLOUDINARY_API_KEY` | From the Cloudinary console |
| `CLOUDINARY_API_SECRET` | From the Cloudinary console |

Post images are uploaded to Cloudinary, so **creating a post fails with a 500 error until the three Cloudinary variables are set**. Every other route works without them.

When it is running you should see:

```text
Backend running on http://localhost:3333
MongoDB connected
```

`npm run dev` restarts on source changes, but not on `.env` changes: stop it and run it again after editing `.env`.

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

The app opens at `http://localhost:3000` and talks to the API at `http://localhost:3333` by default, so no `frontend/.env` is needed for local development. Only to use another backend, create `frontend/.env` with `VITE_API_URL=<backend URL>`.

## API

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/posts` | List posts, newest first |
| `POST` | `/posts` | Create a post (`multipart/form-data`: `image`, `author`, `place`, `description`, `hashtags`) |
| `POST` | `/posts/:id/like` | Add a like |
| `PUT` | `/posts/:id` | Update `description` and `hashtags` |
| `DELETE` | `/posts/:id` | Delete a post |

Socket.IO events sent to clients: `post`, `like`, `post:updated`, `post:deleted`.

## Deploy

Both apps deploy automatically on push to `master`.

### Backend (Render)

The backend runs as a Render web service built from `backend/` with `npm start`. Set `MONGO_URL` (Atlas) and the three Cloudinary variables under the service's **Environment** tab. The free instance spins down when idle, so the first request after a while can take about 50 seconds.

If a deploy fails, Render keeps the previous version live. Check the deploy logs in the Render dashboard.

### Frontend (GitHub Pages)

The [`deploy.yml`](.github/workflows/deploy.yml) workflow builds `frontend/` and publishes it to GitHub Pages. It runs on pushes to `master` that change `frontend/**`, or manually from the Actions tab.

One-time setup:

1. In the repository settings, enable GitHub Pages with the source set to **GitHub Actions**.
2. Add a repository secret named `VITE_API_URL` with the public backend URL (the Render service URL).
