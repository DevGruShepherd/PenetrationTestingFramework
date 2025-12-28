# Penetration Testing Automation Framework

A functional, modular web-application penetration testing framework that automates reconnaissance, scanning for OWASP Top 10 vulnerabilities, basic exploitation checks, and produces clear, professional reports.

## ⚠️ ETHICS & LEGAL REQUIREMENTS

**IMPORTANT: This tool is for authorized security testing only.**

- **Only test intentionally provided lab targets or consenting web applications**
- **Document consent before scanning any target**
- **Never use this tool against systems you do not own or have explicit written permission to test**
- **By using this tool, you agree to use it responsibly and legally**

The authors and contributors are not responsible for misuse of this software. Unauthorized access to computer systems is illegal.

## Features

- 🔍 **Web Crawling & Endpoint Discovery** - Automated discovery of web application endpoints
- 🛡️ **OWASP Top 10 Detection** - Automated checks for:
  - Cross-Site Scripting (XSS)
  - SQL Injection (SQLi)
  - Authentication & Authorization Issues
  - Insecure Direct Object References (IDOR)
  - Cross-Site Request Forgery (CSRF)
  - Server-Side Request Forgery (SSRF)
  - Insecure Deserialization
  - Broken Access Control
  - Security Misconfiguration (Headers, Cookies)
- 📊 **Professional Reporting** - HTML, PDF, and CSV report generation with severity classification
- 🖥️ **Web Dashboard** - Modern web interface for running scans and viewing results
- 💻 **CLI Interface** - Command-line tool for automation and CI/CD integration
- 🐳 **Containerized** - Docker support for easy deployment
- 🔒 **Privacy-Aware** - Automatic redaction of sensitive data (PII, session tokens)

## Quick Start

### Prerequisites

- Python 3.10+
- Node.js 18+ (for frontend)
- Docker & Docker Compose (optional)

See [ENVIRONMENT.md](ENVIRONMENT.md) for detailed setup instructions.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/PenetrationTest_Project.git
cd PenetrationTest_Project
```

2. Set up the backend:
```bash
cd Backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

3. Set up the frontend:
```bash
cd ../Frontend
npm install
```

4. Run the application:
```bash
# Backend (from Backend directory)
uvicorn app.main:app --reload

# Frontend (from Frontend directory)
npm run dev
```

### Using the CLI

```bash
# Start a scan
python -m Backend.cli start-scan https://example.com

# List scans
python -m Backend.cli list-scans

# Show report
python -m Backend.cli show-report <scan_id>
```

## Project Structure

```
PenetrationTest_Project/
├── Backend/              # Python backend (FastAPI)
│   ├── app/
│   │   ├── core/        # Core engine, requester, settings
│   │   ├── modules/     # Vulnerability detection modules
│   │   ├── recon/       # Reconnaissance modules (crawler, fingerprinting)
│   │   ├── models/      # Database models
│   │   ├── routers/     # API endpoints
│   │   └── reports/     # Report generation
│   ├── cli.py           # CLI interface
│   └── requirements.txt
├── Frontend/            # Next.js dashboard
├── docker-compose.yml   # Docker setup
└── README.md
```

## Documentation

- [ENVIRONMENT.md](ENVIRONMENT.md) - Setup and environment requirements
- [CONTRIBUTING.md](CONTRIBUTING.md) - Contribution guidelines
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) - Code of conduct
- [docs/design.md](docs/design.md) - Architecture and design documentation
- [docs/user-guide.md](docs/user-guide.md) - User guide and usage instructions

## Testing

Run tests with pytest:
```bash
cd Backend
pytest
```

## License

MIT License - See [LICENSE](LICENSE) file for details.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Security

If you discover a security vulnerability, please email security@example.com instead of using the issue tracker.
