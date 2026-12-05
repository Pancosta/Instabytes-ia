# Instabytes

REST API for a photo feed in Node.js and Express: lists and creates posts, receives image uploads with Multer and generates the image description with Google Gemini, storing the posts in MongoDB.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

**Live demo:** [pancosta.noprumo.workers.dev/instabytes](https://pancosta.noprumo.workers.dev/instabytes/) (the original API with a demo front-end; MongoDB and Gemini are simulated there)

Built during the **Imersão Dev Back-End com Google Gemini** (Alura).

## Features

- List all posts.
- Create a post from JSON.
- Upload an image (`multipart/form-data`); the file is saved as `uploads/<post id>.png`.
- Generate the post description with Gemini (`gemini-1.5-flash`) from the uploaded image and save it with the alt text.
- Uploaded images served as static files.

## API

| Method | Path | Description |
|---|---|---|
| GET | `/posts` | List posts |
| POST | `/posts` | Create a post (JSON body) |
| POST | `/upload` | Upload an image (field `imagem`) and create its post |
| PUT | `/upload/:id` | Generate the description with Gemini and update the post (`alt` in the JSON body) |

## Project structure

```
server.js                        # Express app, static uploads, port 3000
src/
├── routes/postsRoutes.js        # routes, Multer and CORS
├── controllers/postsControler.js
├── models/postModel.js          # MongoDB queries
├── services/geminiService.js    # Gemini integration
└── config/dbConfig.js           # MongoDB connection
uploads/                         # uploaded images
```

## Getting started

Requirements: Node.js 20.6+ (for `--env-file`), a MongoDB database (e.g. MongoDB Atlas) and a Google Gemini API key.

```bash
git clone https://github.com/Pancosta/Instabytes-ia.git
cd Instabytes-ia
npm install
```

Create a `.env` file:

```env
STRING_CONEXAO=mongodb+srv://<user>:<password>@<cluster>/   # MongoDB connection string
GEMINI_API_KEY=<your key>
```

```bash
npm run dev
```

The API runs at `http://localhost:3000`. CORS is open to `http://localhost:8000` (where the front-end is expected).

## Status

Finished study project. There is no front-end in this repository and no automated tests.
