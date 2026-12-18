# Lost & Found Management System

A web-based Lost & Found Management System that helps users report lost or found belongings, search for items, and connect people with their rightful owners.

## Features

- **User Authentication:** Register and log in securely using JWT.
- **Report Items:** Submit lost or found item reports.
- **Image Upload:** Upload and display item images.
- **Browse Items:** View lost and found items separately.
- **Search Items:** Search reports by item details.
- **Recent Reports:** View recently reported items on the dashboard.
- **My Items:** View reports submitted by the logged-in user.
- **Item Details:** View complete information about a reported item.
- **Mark as Returned:** Allow the report owner to mark an item as returned.
- **Dashboard Statistics:** View lost, found, and returned item counts.

## Tech Stack

**Frontend**
- HTML
- CSS
- JavaScript

**Backend**
- Node.js
- Express.js
- MongoDB Native Driver
- JWT Authentication
- Multer

## Project Structure

```text
Lost-and-Found-Management-System/
│
├── frontend/
│   ├── authentication/
│   │   ├── login.html
│   │   ├── login.js
│   │   ├── register.html
│   │   └── register.js
│   │
│   └── pages/
│       ├── dashboard/
│       ├── lost items/
│       ├── found items/
│       ├── add item/
│       ├── item details/
│       └── my items/
│
├── backend/
│   └── server.js
│
├── .env.example
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/lost-and-found-management-system.git
```

### 2. Navigate to the backend

```bash
cd backend
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the backend directory:

```env
mongo_uri=YOUR_MONGODB_CONNECTION_STRING
jsonwebtoken_secret=YOUR_SECRET_KEY
```

### 5. Start the backend server

```bash
node server.js
```

### 6. Run the frontend

Open the dashboard HTML file using a local development server such as VS Code Live Server.

## Database

- **Database:** `lost_found`
- **Collection:** `items`

MongoDB stores item details, image data, user references, and report status.

## Future Improvements

- Item matching between lost and found reports.
- Email notifications.
- Real-time notifications.
- Advanced search and filtering.
- Improved authentication and session management.

## Project Goal

The main goal of this project is to provide a simple platform where people can report missing belongings, discover found items, and help return belongings to their rightful owners.

---

**Developed as a Full-Stack Web Development Project.**
