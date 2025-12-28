# Setup Checklist

Use this checklist to verify your installation is complete.

## Backend Setup

- [ ] Python 3.10+ installed
- [ ] Virtual environment created and activated
- [ ] Dependencies installed (`pip install -r requirements.txt`)
- [ ] `.env` file created (copy from `.env.example`)
- [ ] Database initialized (run `python Backend/verify_setup.py`)
- [ ] Backend starts without errors (`uvicorn app.main:app --reload`)

## Frontend Setup

- [ ] Node.js 18+ installed
- [ ] Dependencies installed (`npm install`)
- [ ] `.env.local` created with `NEXT_PUBLIC_API_URL`
- [ ] Frontend starts without errors (`npm run dev`)

## Verification Steps

1. **Run setup verification:**
   ```bash
   cd Backend
   python verify_setup.py
   ```

2. **Test backend API:**
   ```bash
   curl http://localhost:8000/health
   ```
   Should return: `{"status":"healthy"}`

3. **Test CLI:**
   ```bash
   python -m Backend.cli list-scans
   ```

4. **Test frontend:**
   - Navigate to `http://localhost:3000`
   - Should see the dashboard

## Common Issues

### Import Errors
- Ensure virtual environment is activated
- Run `pip install -r requirements.txt` again
- Check Python version: `python --version`

### Database Errors
- Ensure SQLite is available
- Check file permissions
- Try deleting `scans.db` and reinitializing

### Frontend Connection Issues
- Verify backend is running on port 8000
- Check `NEXT_PUBLIC_API_URL` in `.env.local`
- Check browser console for errors

### Port Conflicts
- Backend default: 8000
- Frontend default: 3000
- Change ports in configuration if needed

## Next Steps

Once setup is verified:

1. Read [README.md](README.md) for overview
2. Read [docs/user-guide.md](docs/user-guide.md) for usage
3. Read [docs/design.md](docs/design.md) for architecture
4. Test with a lab application (OWASP Juice Shop)

## Getting Help

- Check [docs/user-guide.md](docs/user-guide.md) troubleshooting section
- Review error messages carefully
- Ensure all prerequisites are met
- Check GitHub issues for similar problems


