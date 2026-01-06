# 📄 AI Resume Builder

A **full-stack AI-powered Resume Builder** that helps users craft professional resumes quickly and easily using modern web technologies.  
This project includes a **React frontend**, an **Express/Node.js backend**, a **MongoDB database**, and support for **AI-assisted content generation & PDF export**.

---

## 🚀 Features

✔ User-friendly resume generation interface (forms for personal info, experience, education, skills, projects)  
✔ **AI-generated suggestions** for improving resume content *(if AI integration is enabled / planned)*  
✔ Dynamic live preview of the resume  
✔ Export resume to **PDF**  
✔ Responsive and clean UI  
✔ Backend APIs for resume storage and management  
✔ Planned future integrations: more templates, AI content optimization, auth, etc. :contentReference[oaicite:2]{index=2}

---

## 🛠️ Tech Stack

### 📚 Frontend
- **React** (component-based UI)
- **Vite** (fast development tooling)
- **Tailwind CSS** (utility-first styling)

### ⚙️ Backend
- **Node.js & Express.js** (REST API)
- **MongoDB** (data persistence)
- **Mongoose** (ORM)

### 📄 Resume & AI
- **PDF generation** (Puppeteer, jsPDF or similar)
- **Optional AI integration** (Google Gemini / GPT / other AI for content suggestions) :contentReference[oaicite:3]{index=3}

---

## 🧠 Project Structure

```

AI-Resume-Builder/
├── client/         # React frontend application
├── server/         # Express backend API
├── shared/         # (Optional) shared constants/types
├── .gitignore
└── README.md

````

---

## 🧩 Getting Started

### 🔧 Prerequisites

Make sure you have installed:

- **Node.js (>= 16.x)**
- **npm / yarn**
- **MongoDB** (local or cloud database)

---

### 📥 Install & Setup

#### 1. Clone the repository

```bash
git clone https://github.com/R1sh0bh-1/AI-Resume-Builder.git
cd AI-Resume-Builder
````

---

#### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file with:

```env
PORT=3001
MONGODB_URI=<Your MongoDB connection string>
PDF_OUTPUT_DIR=pdfs             # Where generated PDFs are stored
GEMINI_API_KEY=<Your Gemini or AI Key> # If AI content suggestion enabled
```

Start the backend:

```bash
npm run dev
```

---

#### 3. Frontend Setup

```bash
cd ../client
npm install
```

Create `.env.local` with:

```env
VITE_API_BASE_URL=http://localhost:3001
```

Start the frontend:

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser to view the app.

---

## 📝 Usage

1. Fill in your personal details
2. Add experience, education, skills, projects
3. Live preview updates in real time
4. Export the resume as a PDF
5. *(Optional)* Use AI suggestions to improve phrasing and structure


---

