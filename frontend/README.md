# Frontend

Web client for the Instagram project, built with Vite.

## Current stack

- React 17
- Vite 8
- React Router DOM 5 (`HashRouter`)
- Axios
- Socket.IO Client 4

## Scripts

In the `frontend` directory, use:

```bash
npm install
npm run dev       # dev server at http://localhost:3000
npm run build     # production build in dist/
npm run preview   # serve the build locally
```

## Local environment

The frontend needs the backend running: see [`backend/README.md`](../backend/README.md) for MongoDB, `.env`, and Cloudinary setup.

By default it consumes the API at `http://localhost:3333`, so no `.env` is needed when the backend runs locally. To point to another backend, create a `.env` file in `frontend/`:

```env
VITE_API_URL=https://your-backend.example.com
```

`VITE_API_URL` is read at build time, so restart `npm run dev` (or rebuild) after changing it.

## Pages

| Route | Page | What it does |
| --- | --- | --- |
| `#/` | [`Feed`](src/pages/Feed.jsx) | Lists posts; like, edit, and delete them. Updates live through Socket.IO |
| `#/new` | [`New`](src/pages/New.jsx) | Form to upload an image and create a post |

The API base URL lives in [`src/services/api.js`](src/services/api.js) and is shared by Axios and the Socket.IO connection.

## Development

- Vite runs at `http://localhost:3000` and opens the browser. If the port is taken, it falls back to the next free one.
- The project uses the automatic JSX runtime, so you do not need to import `React` in every component.
- Creating a post returns a 500 error if the backend has no Cloudinary credentials in its `.env`.

## Deploy

The frontend is published to GitHub Pages by the [`deploy.yml`](../.github/workflows/deploy.yml) workflow on every push to `master` that changes `frontend/**`. The build uses the `VITE_API_URL` repository secret as the backend URL. Routing uses `HashRouter` and Vite builds with `base: './'`, so the app works from the Pages subpath without extra server config.
