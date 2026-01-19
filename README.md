# TrustLayer AI 🚀

Full-stack AI-powered contract analysis and trust verification platform. Analyze, validate, and understand contracts using advanced AI models (OpenAI & Anthropic).

**Live Application:** https://trustlayarai-three.vercel.app

---

## 📋 Project Structure

This is a **monorepo** containing both frontend and backend services:

```
trustai/
├── trustlayar_a_i/          # Frontend (React + Vite + Tailwind)
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.ts
│   ├── README.md            # Frontend documentation
│   └── ...
│
├── trustlayer-backend/      # Backend (FastAPI + Docker)
│   ├── app/
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── runtime.txt
│   ├── README.md            # Backend documentation
│   └── ...
│
└── README.md                # This file
```

---

## 🌐 Live Deployment

| Service | URL | Status |
|---------|-----|--------|
| **Frontend** | https://trustlayarai-three.vercel.app | ✅ Live (Vercel) |
| **Backend API** | https://trustlayer-backend-lbuk.onrender.com | ✅ Live (Render) |
| **API Documentation** | https://trustlayer-backend-lbuk.onrender.com/docs | ✅ Live (Swagger) |

---

## ✨ Features

✅ **AI Contract Analysis** — Upload PDFs/DOCX and get instant AI insights  
✅ **Trust Assessment** — Visual confidence indicators & validation  
✅ **Multi-AI Support** — OpenAI GPT & Anthropic Claude integration  
✅ **User Authentication** — Secure JWT-based auth with encrypted passwords  
✅ **Modern UI** — Responsive React + Tailwind CSS design  
✅ **REST API** — Clean, well-documented FastAPI endpoints  
✅ **Docker Deployment** — Containerized for easy scaling  
✅ **Full Type Safety** — TypeScript frontend + Python 3.11 backend  

---

## 🛠 Tech Stack

### Frontend
- **React 18** + TypeScript
- **Vite** — Lightning-fast build tool
- **Tailwind CSS** — Utility-first styling
- **shadcn/ui** — High-quality components
- **Vercel** — Production hosting (auto-deploy)

### Backend
- **FastAPI** — Modern Python web framework
- **Python 3.11** — Latest stable Python
- **SQLAlchemy** — ORM for database
- **SQLite** — Lightweight database
- **Docker** — Containerization
- **Render** — Production hosting

### APIs
- **OpenAI GPT** — For contract analysis
- **Anthropic Claude** — Alternative AI model
- **JWT** — Secure authentication

---

## 🚀 Getting Started

### Prerequisites
- **Node.js 18+** (for frontend)
- **Python 3.11+** (for backend)
- **Git**
- **OpenAI API Key** (from https://platform.openai.com)
- **Anthropic API Key** (from https://console.anthropic.com)

### Quick Start

#### Frontend (React + Vite)

```bash
cd trustlayar_a_i

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local
# Edit .env.local with your backend URL

# Start dev server (http://localhost:8080)
npm run dev

# Build for production
npm run build
```

#### Backend (FastAPI)

```bash
cd trustlayer-backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
cp .env.example .env
# Edit .env with your API keys

# Start development server (http://localhost:5000)
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 5000
```

---

## 📚 Documentation

For detailed information, see:

- **[Frontend README](./trustlayar_a_i/README.md)** — React/Vite setup, components, deployment
- **[Backend README](./trustlayer-backend/README.md)** — FastAPI setup, API endpoints, deployment

---

## 🔄 Workflow

### Making Changes

```bash
# Frontend changes
cd trustlayar_a_i
# Make changes...
git add .
git commit -m "feat: add new feature"

# Backend changes
cd ../trustlayer-backend
# Make changes...
git add .
git commit -m "feat: add new API endpoint"

# Push to GitHub (auto-deploys)
git push origin main
```

### Deployment

- **Frontend:** Vercel auto-deploys on push to `main`
- **Backend:** Render auto-deploys on push to `main`
- **No manual steps needed** — Just push to GitHub!

---

## 📊 Architecture

```
┌──────────────────────────────┐
│   User Browser               │
│  (https://trustlayarai...)   │
└────────────┬─────────────────┘
             │
             │ REST API Calls
             ↓
┌──────────────────────────────┐
│   Vercel (Frontend)          │
│  React + Vite + Tailwind     │
│  https://trustlayarai-three  │
│        .vercel.app           │
└────────────┬─────────────────┘
             │
             │ API Requests
             ↓
┌──────────────────────────────┐
│   Render (Backend)           │
│  FastAPI + Docker + Python   │
│  https://trustlayer-backend  │
│      -lbuk.onrender.com      │
└────────────┬─────────────────┘
             │
      ┌──────┼──────┐
      │      │      │
      ↓      ↓      ↓
    SQLite OpenAI Anthropic
      DB     API    API
```

---

## 🔐 Security

✅ **Secrets Management:**
- `.env` files never committed to git
- Environment variables set in Render/Vercel dashboards
- API keys rotated regularly

✅ **Authentication:**
- JWT tokens for secure user sessions
- bcrypt password hashing
- CORS configured for frontend domain

✅ **Data Protection:**
- HTTPS/TLS in production
- Pydantic validation on all inputs
- SQLAlchemy prevents SQL injection

---

## 🎓 Key Learnings

### Full-Stack Development
- React + FastAPI integration
- Frontend to backend API communication
- Environment variable management
- Deployment automation

### DevOps & Deployment
- Docker containerization
- Vercel frontend deployment
- Render backend deployment
- CI/CD automation

### Software Engineering
- Monorepo organization
- API design best practices
- Authentication & security
- Error handling & logging

See individual READMEs for detailed learnings.

---

## 🐛 Troubleshooting

### Frontend Issues
See [Frontend README](./trustlayar_a_i/README.md#troubleshooting)

### Backend Issues
See [Backend README](./trustlayer-backend/README.md#troubleshooting)

### CORS Errors
Ensure `FRONTEND_URL` in backend `.env` matches your Vercel domain.

---

## 🤝 Contributing

1. Clone the repository:
```bash
git clone https://github.com/krushna1845/trustai.git
cd trustai
```

2. Create feature branch:
```bash
git checkout -b feat/your-feature
```

3. Make changes in either `trustlayar_a_i/` or `trustlayer-backend/`

4. Commit & push:
```bash
git add .
git commit -m "feat: describe your changes"
git push origin feat/your-feature
```

5. Open Pull Request on GitHub

---

## 📦 Dependencies Update

### Check for updates
```bash
# Frontend
cd trustlayar_a_i
npm outdated

# Backend
cd ../trustlayer-backend
pip list --outdated
```

### Security audit
```bash
# Frontend
npm audit

# Backend
pip-audit
```

---

## 📄 License

MIT License — Feel free to use this project for personal or commercial purposes.

---

## 🎯 Future Roadmap

- [ ] Add PostgreSQL support (production database)
- [ ] Implement Redis caching
- [ ] Add rate limiting
- [ ] User analytics dashboard
- [ ] Mobile app (React Native)
- [ ] Advanced document parsing
- [ ] Contract comparison tool
- [ ] Export reports as PDF
- [ ] Multi-language support
- [ ] Dark mode (frontend)

---

## 📞 Contact & Support

- **GitHub Issues:** https://github.com/krushna1845/trustai/issues
- **Frontend Issues:** https://github.com/krushna1845/trustai/issues (label: frontend)
- **Backend Issues:** https://github.com/krushna1845/trustai/issues (label: backend)

---

## 🎉 Deployment Summary

| Environment | Frontend | Backend | Status |
|-----------|----------|---------|--------|
| **Production** | Vercel | Render | ✅ Live |
| **Local Dev** | `npm run dev` | `python -m uvicorn...` | ✅ Ready |
| **Docker** | N/A | Docker image | ✅ Available |

**Last Updated:** January 20, 2026

---

**Made with ❤️ by Krushna Malode**

⭐ If you find this useful, please star the repository!
