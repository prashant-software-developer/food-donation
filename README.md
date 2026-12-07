# Food Donation

> Connects people and organisations with surplus food to those who need it, to cut food waste.

**Status:** Completed (2023, team project) · **Stack:** React, Vite, Node.js, Express, MongoDB

[![Demo video](https://img.youtube.com/vi/uiFmoIfHRp8/0.jpg)](https://www.youtube.com/watch?v=uiFmoIfHRp8)

## About

Donors sign up and list food they can give (type, quantity and expiry). People in need and partner organisations browse what is available. A dashboard shows each user their donations and profile, and an admin view gives an overview of the platform.

## Features

- Sign up and sign in with JWT-based sessions.
- Post a food donation; browse all available food.
- User dashboard with donations and profile, and profile updates.
- Admin dashboard.
- Landing page: about us, vision, partners and how to help.

## API

| Route | What it does |
|---|---|
| `POST /signup`, `POST /signin` | create an account, sign in |
| `POST /fooddonation` | add a donation |
| `GET /allfoods` | list available food |
| `GET /:userId`, `PUT /update` | read and update a user |
| `GET /admin/dashboard` | admin overview |

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React, Vite, React Router, SCSS, styled-components |
| Backend | Node.js, Express, JWT, bcrypt |
| Database | MongoDB with Mongoose |

## Getting started

```bash
git clone https://github.com/prashant-software-developer/food-donation.git
cd food-donation

# API (port 3000)
cd server
npm install
cp .env.example .env    # set JWT_SECRET
npm start

# Web app (port 5173), in a second terminal
cd ../client
npm install
npm run dev
```

The API expects a local MongoDB at `127.0.0.1:27017` (set in `server/config/mongo.js`).

## Team

Built by [Abhyuday-Dev](https://github.com/Abhyuday-Dev), [Prashant Kumar Singh](https://github.com/prashant-software-developer) and [Adityatomarr](https://github.com/Adityatomarr).

## License

MIT, see [LICENSE](LICENSE).

---

<sub>Built by [Prashant Kumar Singh](https://prashantworks.com) · [GitHub](https://github.com/prashant-software-developer) · [LinkedIn](https://www.linkedin.com/in/prashant-product-engineer)</sub>
