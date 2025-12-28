# Environment Setup Guide

This document describes the required software and environment setup for the Penetration Testing Automation Framework.

## Required Software

### Backend Requirements

- **Python**: 3.10 or higher
  - Check version: `python --version` or `python3 --version`
  - Download: https://www.python.org/downloads/

- **pip**: Python package manager (usually included with Python)
  - Check version: `pip --version`

- **Virtual Environment** (recommended):
  - Python venv module (included with Python 3.10+)

- **PDF export prerequisites (WeasyPrint)**:
  - The backend now generates PDF reports using [WeasyPrint](https://doc.courtbouillon.org/weasyprint/stable/). It requires additional native libraries:
    - **Windows:** install GTK/Cairo/Pango via [MSYS2](https://www.msys2.org/) or the official bundles (`winget install Gnome.GtkSharp` also works). After installation, restart the terminal before running `pip install -r requirements.txt`.
    - **macOS:** `brew install cairo pango gdk-pixbuf libffi`.
    - **Linux:** `sudo apt install libcairo2 libpango-1.0-0 libgdk-pixbuf2.0-0 libffi-dev` (package names vary per distro).
  - Once the system libraries are present, the Python dependency `weasyprint` is installed automatically via `requirements.txt`.

### Frontend Requirements

- **Node.js**: 18.0 or higher
  - Check version: `node --version`
  - Download: https://nodejs.org/

- **npm**: Node package manager (included with Node.js)
  - Check version: `npm --version`

### Optional but Recommended

- **Docker**: 20.10 or higher (for containerized deployment)
  - Download: https://www.docker.com/get-started
- **Docker Compose**: 2.0 or higher (usually included with Docker Desktop)
- **Git**: For version control

## Backend Setup

### 1. Create Virtual Environment

**Windows:**
```powershell
cd Backend
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS:**
```bash
cd Backend
python3 -m venv venv
source venv/bin/activate
```

### 2. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Environment Variables

Create a `.env` file in the `Backend` directory:

```env
# Network Configuration
TIMEOUT=10
RETRIES=3
REQUEST_DELAY=1.0

# Scanner Behavior
FOLLOW_REDIRECTS=true
DEBUG=true

# Database
DATABASE_URL=sqlite:///./scans.db

# Security
SECRET_KEY=your-secret-key-here-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

**Important**: Never commit the `.env` file. Use `.env.example` as a template.

### 4. Verify Installation

```bash
python -m pytest test/ -v
```

## Frontend Setup

### 1. Install Dependencies

```bash
cd Frontend
npm install
```

### 2. Environment Variables

Create a `.env.local` file in the `Frontend` directory:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### 3. Verify Installation

```bash
npm run build
```

## Docker Setup (Optional)

### Build and Run

```bash
# Build images
docker-compose build

# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Development Workflow

### Running Backend

```bash
cd Backend
source venv/bin/activate  # or venv\Scripts\activate on Windows
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Running Frontend

```bash
cd Frontend
npm run dev
```

### Running Tests

**Backend:**
```bash
cd Backend
pytest
pytest --cov=app --cov-report=html  # With coverage
```

**Frontend:**
```bash
cd Frontend
npm test
```

## Troubleshooting

### Python Issues

- **Module not found**: Ensure virtual environment is activated
- **Permission errors**: Use `python -m pip install` instead of `pip install`
- **SSL errors**: Update certificates or use `--trusted-host` flag

### Node.js Issues

- **Port already in use**: Change port in `.env.local` or kill process using port
- **Module not found**: Delete `node_modules` and `package-lock.json`, then `npm install`

### Docker Issues

- **Permission denied**: Add user to docker group (Linux) or run as administrator
- **Port conflicts**: Modify ports in `docker-compose.yml`

## IDE Setup

### VS Code

Recommended extensions:
- Python
- Pylance
- ESLint
- Prettier
- Docker

### PyCharm

- Configure Python interpreter to use virtual environment
- Enable type checking
- Configure pytest as test runner

## Additional Resources

- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)
- [Node.js Documentation](https://nodejs.org/docs/)
- [Docker Documentation](https://docs.docker.com/)


