# 👻 Ghost Blog & Paranormal Sightings Web Server

A lightweight **Node.js** web application that serves multiple static pages and allows users to browse ghost stories, view paranormal sightings, and submit new sighting reports. The project demonstrates server-side routing, static file serving, request handling, and modular application architecture using **Node.js**.

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 About

This project is a **Node.js web server** that hosts a paranormal-themed website. Users can:

- Read ghost stories
- Browse reported paranormal sightings
- Submit new ghost sightings
- Navigate between multiple pages
- Access static assets such as images and stylesheets

The application follows a modular folder structure, separating routing, request handlers, utilities, data, and static assets.

---

## ✨ Features

- 👻 Multi-page website
- 📖 Ghost stories page
- 🔦 Paranormal sightings page
- ➕ Submit new sighting reports
- 🗂️ Modular Node.js architecture
- 📦 Static file serving
- 📄 JSON data handling
- ⚡ Lightweight and fast
- 💻 Beginner-friendly codebase

---

## 🛠️ Tech Stack

- Node.js
- JavaScript (ES6)
- HTML5
- CSS3
- JSON

---

## 📂 Project Structure

```text
ROUTES&PATHS/
│
├── data/
│   ├── data.json
│   └── stories.js
│
├── events/
│   └── sightingEvents.js
│
├── handlers/
│   └── routeHandlers.js
│
├── public/
│   ├── images/
│   │   ├── candle-logo.png
│   │   └── ghostbg.jpg
│   │
│   ├── index.html
│   ├── news.html
│   ├── sightings.html
│   ├── upload-sighting.html
│   │
│   ├── index.css
│   ├── index.js
│   ├── news.js
│   └── upload-sighting.js
│
├── utils/
│   ├── addNewSighting.js
│   ├── createAlert.js
│   ├── getContentType.js
│   ├── getData.js
│   ├── parseJSONBody.js
│   ├── sanitizeInput.js
│   ├── sendResponse.js
│   └── serveStatic.js
│
├── server.js
├── package.json
└── README.md
```

---

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/mokshit510/ghost-blog-server.git
```

### Navigate to the project

```bash
cd ghost-blog-server
```

### Install dependencies

```bash
npm install
```

### Start the server

```bash
node server.js
```

or

```bash
npm start
```

The application will run on the configured local server (for example, `http://localhost:3000`).

---

## 📌 Website Pages

### 🏠 Home

- Landing page
- Navigation to all sections

### 👻 Ghost Stories

- Browse paranormal stories
- Read spooky experiences

### 🔦 Sightings

- View reported paranormal sightings
- Display stored data

### ➕ Upload Sighting

- Submit a new paranormal sighting
- Data validation before storing

### ❌ 404 Page

- Custom page for invalid routes

---

## 📚 Concepts Practiced

- Node.js HTTP Server
- Routing
- Static File Serving
- Request Handling
- JSON Data Management
- Custom Utility Functions
- Input Validation
- Event Handling
- Modular Folder Structure
- Frontend & Backend Integration

---

## 🔮 Future Improvements

- 🗄️ Database integration (MongoDB/MySQL)
- 👤 User authentication
- ❤️ Like and comment system
- 🔎 Search ghost stories
- 📂 Story categories
- 📸 Image uploads
- 🌙 Dark mode
- 📊 Admin dashboard
- ☁️ Cloud deployment

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.

2. Create a feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Mokshit Verma**

- GitHub: https://github.com/mokshit510
- LinkedIn: https://www.linkedin.com/in/mokshit-verma-136b55396/

---

⭐ If you found this project useful, consider giving it a **star** on GitHub!