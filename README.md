# Blog-API

A small REST API for blog posts, built with Node.js and Express. Posts live in memory, so data resets when the server restarts.

## Stack

- Node.js (ES modules)
- Express 5
- nodemon (dev auto-restart)

## Setup

```bash
git clone https://github.com/Basel00s/Blog-API.git
cd Blog-API
npm install
npm start
```

The server listens on `http://localhost:3000`.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/posts` | List all posts. Add `?term=word` to search title, content and category |
| GET | `/posts/:id` | Get one post (404 if missing) |
| POST | `/posts` | Create a post (201) |
| PUT | `/posts/:id` | Replace title, content, category and tags (404 if missing) |
| DELETE | `/posts/:id` | Delete a post (204, or 404 if missing) |

Post body:

```json
{
  "title": "My post",
  "content": "Some text",
  "category": "Technology",
  "tags": ["Node", "Express"]
}
```

`id`, `createdAt` and `updatedAt` are set by the server.

## Example

```bash
curl -X POST http://localhost:3000/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello","content":"First post","category":"Life","tags":["intro"]}'

curl "http://localhost:3000/posts?term=express"
```

## Structure

```
server.js        # app entry, mounts /posts
routes/          # route definitions
controllers/     # request handlers
models/          # in-memory post store (6 sample posts)
middleware/      # empty for now
```

## Notes

- No database yet, no input validation.
