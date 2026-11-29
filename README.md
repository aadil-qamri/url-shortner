# 🔗 BitLinks | Custom URL Shortener

A full-stack URL shortener built with **Next.js** and **MongoDB**. Paste a long link, choose your own short alias, and share a clean link that redirects to the original page.

🌐 **Live demo:** [bitlink-v6.vercel.app](https://bitlink-v6.vercel.app)

<!-- Add a screenshot: save it as public/screenshot.png, then uncomment the line below -->
<!-- ![BitLinks screenshot](/public/screenshot.png) -->

## ✨ Features

- **Custom short links:** you pick the alias, for example `yourdomain.com/my-portfolio`
- **Instant redirects:** visiting a short link looks up the alias in MongoDB and redirects to the original URL
- **Duplicate protection:** the API rejects an alias that is already taken
- **Fallback:** an unknown alias redirects to the home page
- **Toast notifications:** success and error messages with `react-toastify`
- **Multi-page app:** Home, Shorten, About and Contact pages
- **Responsive UI** built with Tailwind CSS

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router) |
| UI | React 19, Tailwind CSS 4 |
| Database | MongoDB (official `mongodb` driver) |
| Notifications | react-toastify |
| Deployment | Vercel |

## ⚙️ How It Works

1. On the **Shorten** page you enter a long URL and a preferred alias.
2. The page sends them to `POST /api/genrate`.
3. The API checks whether the alias already exists in the `url` collection of the `bitlinks` database. If it does, it returns an error message. If not, it saves `{ url, shorturl }`.
4. When someone opens `/<alias>`, the dynamic route `app/[shorturl]/page.js` finds the matching document and redirects to the saved URL.

### API

**`POST /api/genrate`**

Request body:

```json
{ "url": "https://example.com/some/very/long/link", "shorturl": "my-link" }
```

Response:

```json
{ "success": true, "error": false, "message": "URL Genrated Successfully" }
```

If the alias is taken:

```json
{ "success": false, "error": true, "message": "Short URL Already Exists" }
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- A MongoDB database (a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster works)

### 1. Clone and install

```bash
git clone https://github.com/aadil-qamri/url-shortner.git
cd url-shortner
npm install
```

### 2. Environment variables

Create a `.env.local` file in the project root:

```env
MONGODB_URI=your_mongodb_connection_string
NEXT_PUBLIC_HOST=http://localhost:3000
```

- `MONGODB_URI` is your MongoDB connection string.
- `NEXT_PUBLIC_HOST` is the base URL of the app. Use your deployed URL in production.

The app uses a database named `bitlinks` and a collection named `url`. MongoDB creates both automatically on the first insert.

### 3. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Other scripts

| Command | Description |
|---|---|
| `npm run build` | Create a production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |

## 📁 Project Structure

```
url-shortner/
├── app/
│   ├── [shorturl]/   # Dynamic route: looks up the alias and redirects
│   ├── api/genrate/  # POST endpoint that saves a new short link
│   ├── shorten/      # Page with the URL form
│   ├── about/
│   ├── contact/
│   ├── layout.js
│   └── page.js       # Home page
├── components/       # Shared UI components
├── lib/mongodb.js    # MongoDB connection
└── public/           # Static assets
```

## 🔭 Possible Improvements

- Validate that the input is a real URL before saving
- Generate a random alias when the field is left empty
- Track click counts per link
- Add user accounts so people can manage their own links
- Rename the `genrate` API route to `generate`

## 👤 Author

Built by [Aadil Qamri](https://github.com/aadil-qamri)
