# Digital ID: A Smart ID Management SaaS

A cloud-based platform that lets institutions (colleges, schools, organizations) issue, manage and verify digital ID cards, replacing printed cards with QR-verifiable digital identities.

**Live demo (client):** https://digital-id-web-o9eq.vercel.app/

> Status: actively under development. The backend is built; frontend-to-API integration and additional features are in progress (see Roadmap).

## Features

- Institution-level ID management: create and manage member records and their digital ID cards
- QR code based verification: scan a card to instantly check whether an ID is valid
- Secure authentication and role-based access [admin / institution / member - edit to match your code]
- REST API with MongoDB for persistent storage

## Tech Stack

| Layer    | Technology                          |
| -------- | ----------------------------------- |
| Frontend | Next.js, React [+ Tailwind CSS]     |
| Backend  | Node.js, Express.js                 |
| Database | MongoDB (Mongoose)                  |
| Auth     | [JWT / cookies - edit to match]     |
| Hosting  | Vercel (client)                     |

## Project Structure

```
DigitalIDWeb/
├── client/   # Next.js frontend
└── server/   # Express + MongoDB backend (REST API)
```

## Getting Started

### Prerequisites
- Node.js 18+
- A MongoDB database (local or MongoDB Atlas)

### 1. Clone the repo
```bash
git clone https://github.com/Shubhamsharma2002/DigitalIDWeb.git
cd DigitalIDWeb
```

### 2. Run the backend
```bash
cd server
npm install
```
Create a `.env` file in `server/`:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```
Then start it:
```bash
npm run dev
```

### 3. Run the frontend
```bash
cd client
npm install
```
Create a `.env.local` file in `client/`:
```env
NEXT_PUBLIC_API_URL=http://localhost:5000
```
Then start it:
```bash
npm run dev
```
The app will be available at http://localhost:8000.

## Roadmap

- [ ] Complete frontend integration with all backend APIs
- [ ] Role-based dashboards (admin / institution / member)
- [ ] Digital ID card generation and download
- [ ] Bulk member import (CSV)
- [ ] Automated tests and CI
- [ ] API documentation

## 👤 Author : Shubham Sharma



Feel free to connect with me:

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Shubhamsharma2002)  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shubhamsharma2026/)   [![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shubhamjii2002@gmail.com)