# Backend

Instagram project API.

## Current stack

- Node.js
- Express
- Mongoose
- Socket.IO
- Multer
- Sharp

## Scripts

In the `backend` directory, use:

```bash
npm install
npm run dev
```

## Local environment

The backend expects a `.env` file in `backend/` with the variables below:

```env
MONGO_URL=mongodb://localhost:27017/instagram
PORT=3333
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

### Cloudinary

Post images are uploaded to [Cloudinary](https://cloudinary.com/console) instead of the local filesystem, since hosts like Render's free tier wipe local disk on every restart/redeploy. Create a free account, then copy the Cloud Name, API Key, and API Secret from the console into `.env`.

### MongoDB

For local development, run MongoDB on your machine instead of depending on an Atlas cluster (Atlas free-tier clusters auto-pause after 30 days of inactivity). On macOS, with Homebrew:

```bash
brew tap mongodb/brew
brew trust mongodb/brew   # newer Homebrew versions refuse untrusted taps
brew install mongodb-community
brew services start mongodb-community
```

This serves MongoDB on `localhost:27017`. Alternatively, `docker compose up -d` starts a `mongo:7` container on the same port, with data persisted in a named volume. To use Atlas instead, set `MONGO_URL` to your Atlas connection string (see `.env.example`).

## Main routes

- `GET /posts`
- `POST /posts`
- `POST /posts/:id/like`
- `PUT /posts/:id`
- `DELETE /posts/:id`

## Notes

- The server runs by default at `http://localhost:3333`.
- If MongoDB is not reachable (local or Atlas), the backend exits with a connection error.
- Socket.IO is used to update the feed in real time.
- Post images are uploaded straight to Cloudinary (see above); the `image` field stores the Cloudinary URL.
