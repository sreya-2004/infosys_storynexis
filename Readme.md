# 📖 Storynexis – Frontend Documentation

## 👩‍💻 Frontend Developer: Sreya Sudheer

Storynexis is an AI-powered interactive storytelling platform. This document focuses specifically on the **Frontend implementation**, built using React and Vite, designed to provide an immersive and modern creative writing experience.

---

# 🎨 Frontend Overview

The frontend of Storynexis is responsible for:

* User interaction and story input
* Tone, length, and option selection
* Displaying AI-generated story continuations
* Managing story building flow
* Providing a responsive and visually engaging UI

The interface follows a **two-state design system**:

1. Initial Setup Screen (Story Configuration)
2. Immersive Writing Mode (Story Builder Interface)

---

# 🚀 Tech Stack (Frontend)

* **React 19**
* **Vite 7**
* **JavaScript (JSX)**
* **Pure CSS (Glassmorphism UI)**

---

# ✨ Key Frontend Features

## 🎭 Story Setup Interface

* Genre selection dropdown
* Story title input
* Opening line input
* Auto-generate opening support (if left blank)
* Form validation with user-friendly error messages

## 🤖 AI Continuation Controls

* Tone selection (Dark, Emotional, Humorous, Inspirational, Mysterious, Adaptive)
* Length selection (Short, Medium, Long)
* Option count selector (1–3 continuations)
* Optional guidance input field

## 📖 Story Builder Mode

* Live story preview panel
* Modal popup to display AI-generated continuation options
* "Choose" button to append selected continuation
* Real-time UI updates without page reload

## 💾 Story Management

* Save story as `.txt` file
* Confirmation dialog before starting a new story
* Smooth state reset for new book creation

## 🎨 UI/UX Highlights

* Full-screen glassmorphism design
* Deep purple creative theme
* Floating animated storytelling icons
* Responsive layout (Desktop, Tablet, Mobile)
* Clean transitions between states

---

# 📁 Frontend Folder Structure

```
Frontend/
│
├── public/              # Static assets
├── src/
│   ├── App.jsx          # Main component logic
│   ├── App.css          # Main UI styling & animations
│   ├── simplified.css   # Story panel styles
│   ├── main.jsx         # React entry point
│   └── index.css        # Global styles
│
├── index.html           # Root HTML template
├── package.json         # Project dependencies
└── vite.config.js       # Vite configuration
```

---

# ⚙️ How to Run Frontend Locally

## 1️⃣ Navigate to Frontend Folder

```
cd Frontend
```

## 2️⃣ Install Dependencies

```
npm install
```

## 3️⃣ Start Development Server

```
npm run dev
```

## 4️⃣ Open in Browser

```
http://localhost:5173
```

---

# 🔗 Backend Integration

The frontend communicates with the FastAPI backend using HTTP requests.

* Backend Base URL: `http://localhost:8000`
* API Endpoint: Story continuation generation

The frontend sends:

* Current story content
* Selected tone
* Length preference
* Number of options
* Optional user guidance

The backend returns:

* 1–3 AI-generated continuation options

The frontend then displays them in a modal for user selection.

---

# 🧠 State Management Logic

The application manages multiple states including:

* Story title
* Genre
* Opening line
* Story content
* Tone selection
* Length selection
* Option count
* Generated options
* Modal visibility

State updates are handled using React hooks to ensure smooth UI rendering.

---

# 🎯 Design Goals

* Provide distraction-free creative writing
* Make AI interaction intuitive
* Maintain modern and elegant UI aesthetics
* Ensure responsive performance
* Keep user experience smooth and interactive

---

# 🔮 Planned Frontend Enhancements

* User authentication UI
* Story history dashboard
* Export to PDF/DOCX
* Real-time streaming response display
* Character tracking panel
* Dark/Light mode toggle
* Improved animations and micro-interactions

---

# 🏆 Contribution

Frontend developed as part of the Storynexis group project.

Focus Areas:

* UI/UX design
* React component architecture
* API integration
* State management
* Responsive layout implementation

---

# 📌 Notes

* Ensure backend server is running before generating continuations.
* GPU acceleration is handled on backend.
* Model files are not required for frontend setup.

---

✨ Built with creativity and modern React best practices.

Happy Story Writing! 📖✨
