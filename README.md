# 🍢 Pinoy Bites API
> A simple and unique API for discovering **Filipino street foods** with random regional recommendations.

---

## ✨ Feature
- Get a **random street food suggestion** with optional region filter (`GET /api/foods/random?region=`).
- Browse foods and details.
- Search vendors by city or food.
- Add new vendors.

---

## 🛠️ Tech Stack
- **Node.js + Express.js**
- Middleware: Helmet, CORS, Morgan, Body-parser
- Data: JSON file (easy to demo, extensible to DB)
- Swagger UI for API docs

---

## 🚀 Installation & Setup

```bash
# Clone repo
git clone https://github.com/<your-org>/pinoy-bites-api.git
cd pinoy-bites-api

# Install dependencies
npm install

# Run in dev mode
npm run dev

# or run normally
npm start
