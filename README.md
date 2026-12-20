# Blogify

Blogify lets writers publish illustrated posts and readers find articles, profiles and discussions.

[Live site](https://abdurrah0006.github.io/blogify/) · [Render API health](https://blogify-api-bxmx.onrender.com/api/health) · [Case study](https://abdurrah0006.github.io/#/projects/blogify)

![Blogify preview](screenshots/cover.webp)

## What it does

Search and pagination narrow the feed. Article pages connect the post to its author and comments, and writers can revisit their own posts.

- Post editor
- Search
- Pagination
- Comments
- Author profiles
- Image uploads

## Technology

`React` · `Vite` · `Node.js` · `Express` · `MongoDB` · `Multer`

React uses an Axios client for the Express API. MongoDB holds post metadata and Multer accepts uploaded media.

## Run locally

Use Node.js 24 and npm. From the repository root, run

```sh
cd "BlogApp/frontend"
npm ci --legacy-peer-deps
npm run dev
```

Open the address printed by Vite. Run `npm run build` to produce a production build.

## API setup

In a separate terminal, install the server with Node.js 24 and create a local configuration file.

```sh
cd "BlogApp/backend"
npm ci --legacy-peer-deps
cp .env.example .env
# Configure the values before starting the API
npm start
```

Set MONGO_URI to a development database. Use a unique JWT_SECRET and set CLIENT_URL to your frontend origin. The local frontend expects the API on port 5000.

## Hosting

GitHub Actions builds the frontend with the public `API_ORIGIN` repository variable set to [https://blogify-api-bxmx.onrender.com](https://blogify-api-bxmx.onrender.com/api/health). Render serves the API from `BlogApp/backend`. The allowed Pages origin is `https://abdurrah0006.github.io`. Server credentials belong in Render environment settings.

Render’s free service sleeps after 15 minutes without traffic. Allow about a minute for the first request. The frontend shows a connection message with a retry option.

The hosted portfolio demo uses a temporary MongoDB instance. Use fictional data only. Records and local uploads can disappear when the service sleeps, restarts or redeploys. For persistent records configure MONGO_URI and a unique JWT_SECRET, use npm start and provide external storage for uploads. The render.yaml blueprint describes this persistent-database option.

## Implementation notes

An upload path returned by the API is relative to that server. The browser needs the API origin to display it on a separate Pages site.

I learned to test the whole publishing cycle with a new session so cached content cannot hide a broken image path.

## More screenshots

![Blogify view 2](screenshots/view-1.webp)

![Blogify view 3](screenshots/view-2.webp)

## Deployment

The Pages workflow publishes from `main`. [View the workflow](.github/workflows/pages.yml).
