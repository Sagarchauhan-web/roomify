# 🏠 Roomify

**Build beautiful spaces at the speed of thought.**

Roomify is an AI-first design environment that transforms 2D floor plans into stunning 3D visualizations — instantly. Upload a floor plan, and Roomify renders a fully furnished, photorealistic 3D view powered by AI, complete with a before-and-after comparison slider.

![Landing Page](showcase/Screenshot%202026-02-25%20135842.png)

---

## ✨ Features

- 🖼️ **Floor Plan Upload** — Drag-and-drop or click to upload JPG/PNG floor plans (up to 10 MB)
- 🤖 **AI-Powered 3D Rendering** — Automatically generates photorealistic 3D visualizations from your floor plan
- 🔀 **Before & After Comparison** — Interactive slider to compare the original floor plan with the AI-rendered output
- 📤 **Export & Share** — Download your rendered design as a PNG or share it with others
- ☁️ **Cloud-Backed Projects** — All projects are persisted via [Puter.js](https://puter.com/) with built-in authentication
- 🗂️ **Project Gallery** — Browse and revisit your past designs from a unified dashboard

---

## 📸 Showcase

### Home Page — Authenticated View

![Authenticated Home](showcase/Screenshot%202026-02-25%20135917.png)

### AI Rendering in Progress

![Rendering](showcase/Screenshot%202026-02-25%20135925.png)

### 3D Visualization Result

![3D Result](showcase/Screenshot%202026-02-25%20135944.png)

### Before & After Comparison

![Before and After](showcase/Screenshot%202026-02-25%20135954.png)

---

## 🛠️ Tech Stack

| Layer                | Technology                                                               |
| -------------------- | ------------------------------------------------------------------------ |
| **Framework**        | [React Router v7](https://reactrouter.com/) (SSR)                        |
| **Language**         | TypeScript                                                               |
| **Styling**          | Tailwind CSS v4                                                          |
| **AI Generation**    | Custom AI action via `generate3DView`                                    |
| **Cloud & Auth**     | [Puter.js](https://puter.com/)                                           |
| **UI Icons**         | [Lucide React](https://lucide.dev/)                                      |
| **Image Comparison** | [react-compare-slider](https://github.com/nerdyman/react-compare-slider) |
| **Build Tool**       | Vite 7                                                                   |

---

## 🚀 Getting Started

### Prerequisites

- Node.js ≥ 20
- npm

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env.local` file in the project root:

```env
VITE_PUTER_WORKER_URL=<your-puter-worker-url>
```

### Development

Start the development server with HMR:

```bash
npm run dev
```

Your application will be available at `http://localhost:5173`.

### Production Build

```bash
npm run build
npm run start
```

---

## 🐳 Docker Deployment

```bash
docker build -t roomify .
docker run -p 3000:3000 roomify
```

Deploy to any Docker-compatible platform — AWS ECS, Google Cloud Run, Azure Container Apps, Fly.io, Railway, and more.

---

## 📁 Project Structure

```
roomify/
├── app/
│   ├── routes/
│   │   ├── home.tsx              # Landing page with upload & project gallery
│   │   └── visualizer.$id.tsx    # AI visualizer with rendering & comparison
│   ├── root.tsx                  # App root with auth context
│   └── app.css                   # Global styles
├── components/
│   ├── Navbar.tsx                # Navigation bar with auth controls
│   ├── Upload.tsx                # File upload component
│   └── ui/Button.tsx             # Reusable button component
├── lib/
│   ├── ai.action.ts              # AI 3D generation logic
│   ├── puter.action.ts           # Puter.js cloud CRUD operations
│   ├── puter.hosting.ts          # Image hosting via Puter
│   └── constants.ts              # Environment config
├── showcase/                     # App screenshots
└── public/                       # Static assets
```

---

## 📄 License

This project is private.

---

Built with ❤️ using React Router, Puter.js, and AI.
