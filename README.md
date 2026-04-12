# 🔑 Password Strength Advisor

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Ollama](https://img.shields.io/badge/Ollama-Local_LLM-black?style=for-the-badge&logo=ollama&logoColor=white)](https://ollama.com)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**AI-Powered Password Strength Advisor — Entropy Analysis, Breach Detection & Policy Generation**

[Features](#-features) • [Quick Start](#-quick-start) • [Architecture](#-architecture) • [Tech Stack](#-tech-stack) • [CLI Reference](#-cli-reference)

</div>

---

## 🎯 One-Liner

Enterprise-grade password security analysis with Shannon entropy calculation, breach database checking, NIST SP 800-63B policy generation — all running 100% locally with Ollama. No cloud APIs, no data leaks, no subscription fees.

---

## 🏗️ Architecture

```
┌────────────────────────────────┐
│   CLI / Web UI (Streamlit)     │
│   - Password input             │
│   - Real-time visualization    │
└────────────────┬───────────────┘
                 │
┌────────────────▼───────────────┐
│   Processing Engine            │
│   - Entropy calculation        │
│   - Pattern matching           │
│   - Breach detection           │
│   - Policy generation          │
└────────────────┬───────────────┘
                 │
┌────────────────▼───────────────┐
│   Ollama (Local LLM)           │
│   - Gemma 4 or Llama3.2        │
│   - AI-powered analysis        │
│   - No data transmission       │
└────────────────────────────────┘
```

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔢 **Entropy Calculator** | Shannon entropy with pattern penalty scoring |
| 🛡️ **Breach Detection** | Local dictionary + leet speak variation checks |
| 📋 **NIST Policy** | SP 800-63B compliant policy generation |
| 🎲 **Password Generator** | Cryptographic secure passwords with Fisher-Yates shuffle |
| 📊 **Bulk Analysis** | Analyze multiple passwords from file input |
| 🤖 **AI Analysis** | LLM-powered deep analysis with masked characteristics |
| 🌐 **Web UI** | Streamlit interface with interactive visualizations |
| 🔐 **100% Local** | All processing stays on your machine — zero cloud transmission |
| ⚡ **REST API** | FastAPI endpoint for programmatic access |
| 🐳 **Docker Ready** | One-command deployment with Docker Compose |

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.10+**
- **Ollama** installed and running ([ollama.com](https://ollama.com))
- A local LLM model (e.g., `ollama pull llama3.2`)

### Installation

```bash
# Clone the repository
git clone https://github.com/kennedyraju55/password-strength-advisor.git
cd password-strength-advisor

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate    # Windows

# Install dependencies
pip install -r requirements.txt
```

### First Run

```bash
# Start Ollama (if not already running)
ollama serve

# Pull a model (first time only)
ollama pull llama3.2

# Run the tool
python -m src.password_advisor.cli --password "MyP@ssw0rd123!"
```

### Docker Deployment

```bash
git clone https://github.com/kennedyraju55/password-strength-advisor.git
cd password-strength-advisor
docker compose up
# Open http://localhost:8501
```

---

## 📚 CLI Reference

### Analyze Password
```bash
python -m src.password_advisor.cli --password "MyP@ssw0rd123!"
```

### Breach Check
```bash
python -m src.password_advisor.cli --password "password123" --breach-check
```

### AI Analysis
```bash
python -m src.password_advisor.cli --password "MyP@ssw0rd" --analyze
```

### Generate Passwords
```bash
python -m src.password_advisor.cli generate --length 20 --count 10
```

### Show NIST Policy
```bash
python -m src.password_advisor.cli policy
```

### Bulk Analyze
```bash
python -m src.password_advisor.cli bulk --file passwords.txt
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Language** | Python 3.10+ |
| **CLI Framework** | Click |
| **Web UI** | Streamlit |
| **REST API** | FastAPI |
| **Local LLM** | Ollama (Gemma 4 / Llama3.2) |
| **Terminal UI** | Rich |
| **Async HTTP** | aiohttp |
| **Testing** | pytest |
| **Containerization** | Docker & Docker Compose |

---

## 📂 Project Structure

```
password-strength-advisor/
├── src/
│   └── password_advisor/
│       ├── __init__.py
│       ├── core.py          # Entropy, breach check, policy, generator
│       ├── cli.py           # Click CLI interface
│       ├── api.py           # FastAPI endpoints
│       └── config.py        # Configuration loader
├── tests/
│   ├── test_core.py
│   └── test_cli.py
├── config.yaml              # Model and security settings
├── Dockerfile               # Container configuration
├── docker-compose.yml       # Full stack with Ollama
├── requirements.txt         # Python dependencies
└── README.md
```

---

## 🧪 Testing

```bash
# Run all tests
pytest tests/ -v

# With coverage
pytest tests/ --cov=src/password_advisor --cov-report=term-missing

# Specific test file
pytest tests/test_core.py -v
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Nrk Raju Guthikonda**  
Senior Software Engineer @ Microsoft • Copilot Search Infrastructure

- 🔗 [GitHub](https://github.com/kennedyraju55)
- 💼 [LinkedIn](https://linkedin.com/in/nrk-raju-guthikonda-504066a8/)
- ✍️ [dev.to](https://dev.to/kennedyraju55)
- 📧 [Email](mailto:rajug058@gmail.com)

---

<div align="center">

**Built with ❤️ using 100% local AI — No cloud, no data leaks, no subscriptions**

[⬆ Back to Top](#-password-strength-advisor)

</div>
