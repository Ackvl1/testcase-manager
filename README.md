# AI Test Case Manager

A modern test case management platform built with **Flask + Vue 3 + MySQL**, featuring AI-powered intelligent test case generation, Excel batch upload, and project management.

![Project Screenshot](img.png)

## ✨ Features

- **Project Management** — Create, edit, and delete test projects with descriptions and maintainers
- **Excel Batch Upload** — Upload `.xlsx` files with intelligent parsing, duplicate detection, and selective import
- **AI Test Case Generation** — Generate test cases from requirement documents using AutoGen + OpenAI
- **Multi-format Document Support** — Parse Word, PDF, Markdown documents for AI analysis
- **AI Model Configuration** — Support for multiple AI providers (Qwen, DeepSeek, GPT-4, Claude, etc.)
- **Execution Logs** — Real-time logging and monitoring of AI generation processes
- **Modern UI** — Responsive interface built with Element Plus

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.8+, Flask, Flask-CORS, Flask-MySQLdb |
| Frontend | Vue 3, Vue Router, Element Plus, Vite |
| Database | MySQL 5.7+ |
| AI Engine | AutoGen, OpenAI API, Browser-use, Playwright |
| Document Processing | python-docx, PyPDF2, markdown, pandas, openpyxl |

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- Node.js 20.19+ or 22.12+
- MySQL 5.7+

### 1. Clone & Setup

```bash
git clone https://github.com/YOUR_USERNAME/testcase-manager.git
cd testcase-manager
```

### 2. Backend

```bash
# Install dependencies
pip install -r requirements.txt

# Configure database
cp .env.example .env
# Edit .env with your MySQL credentials

# Initialize database
mysql -u root -p < db_init.sql

# Start backend
cd backend
python app.py
```

Backend runs at `http://localhost:5000`

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at `http://localhost:5173`

### 4. AI Configuration

Navigate to the Settings page in the web UI to configure your AI model (API key, model URL, version). No code changes needed — all configs are managed through the interface.

## 📁 Project Structure

```
testcase-manager/
├── backend/
│   ├── app.py              # Flask entry point
│   ├── models/             # Database models
│   ├── routes/             # API routes
│   │   ├── project.py      # Project management
│   │   ├── test_case.py    # Test case CRUD
│   │   ├── upload.py       # Excel upload
│   │   ├── ai_generate.py  # AI generation
│   │   ├── ai_config.py    # AI config management
│   │   └── logs.py         # Execution logs
│   ├── services/           # Business logic
│   └── ai_test_cases/      # AI engine (AutoGen agents)
│       └── src/
│           ├── agents/      # AI agents
│           ├── services/    # Document processing, export
│           ├── models/      # Data models
│           └── utils/       # Config, logging, parsing
├── frontend/
│   └── src/
│       ├── views/          # Vue page components
│       ├── api/            # Axios API layer
│       └── components/     # Reusable components
├── config.py               # Database config (env vars)
├── db_init.sql             # Database schema
├── requirements.txt        # Python dependencies
└── .env.example            # Environment template
```

## 📊 Database Schema

- **projects** — Test project metadata
- **test_cases** — Individual test cases with steps, expected results, priority
- **project_cases** — Many-to-many project-case associations
- **ai_test_generation_history** — AI generation history and statistics
- **ai_configs** — AI model configurations

## 🔧 Environment Variables

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DB=testcase_manager
```

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/amazing`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
