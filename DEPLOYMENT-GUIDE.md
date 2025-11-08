# 🚀 Railway Deployment Guide - BookVerse

## ✅ Application is Ready for Deployment!

All necessary files have been created and the application is configured for Railway deployment.

## 📋 What Was Created

### Application Structure
- ✅ **`app/`** - Main application directory
  - `main.py` - FastAPI application
  - `config.py` - Configuration management
  - `database.py` - Database setup
  - `security.py` - Authentication and security
  - `models/` - Database models (User, Book, Subscription, ReadingProgress)
  - `routers/` - API routes (auth, books, upload, import)
  - `services/` - Business logic services

### Templates
- ✅ **`templates/`** - HTML templates
  - Homepage, login, signup
  - Book listing, reading interface
  - Upload and import pages

### Database
- ✅ **`alembic/`** - Database migrations
  - Initial migration created
  - Auto-runs on Railway deployment

### Configuration Files
- ✅ **`railway.toml`** - Railway deployment config
- ✅ **`start.sh`** - Startup script (uses PORT env variable)
- ✅ **`Procfile`** - Process file
- ✅ **`nixpacks.toml`** - Build configuration
- ✅ **`requirements.txt`** - Python dependencies

## 🚂 Deploying to Railway

### Step 1: Commit and Push to GitHub

```bash
git add .
git commit -m "Ready for Railway deployment"
git push origin main
```

### Step 2: Create Railway Project

1. Go to https://railway.app
2. Sign up or log in
3. Click **"New Project"**
4. Select **"Deploy from GitHub repo"**
5. Choose your repository: `Project-BookVerse-2`

### Step 3: Add PostgreSQL Database

1. In your Railway project, click **"New"**
2. Select **"Database"**
3. Choose **"PostgreSQL"**
4. Railway automatically:
   - Creates the database
   - Sets `DATABASE_URL` environment variable
   - Links it to your service

### Step 4: Set Environment Variables

In Railway dashboard → Your Service → Variables, add:

```
SECRET_KEY=your-secret-key-here
ENV=production
```

**Generate SECRET_KEY:**
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Or use this online tool: https://generate-secret.vercel.app/32

### Step 5: Deploy!

Railway will automatically:
1. ✅ Detect Python project
2. ✅ Install dependencies from `requirements.txt`
3. ✅ Run database migrations
4. ✅ Start the application
5. ✅ Assign a PORT (automatically)
6. ✅ Provide a public URL

## 🔍 Testing Your Deployment

### 1. Health Check
Visit: `https://your-app.railway.app/healthz`

Expected response:
```json
{
  "ok": true,
  "status": "healthy",
  "port": 12345
}
```

### 2. Homepage
Visit: `https://your-app.railway.app/`

Should show the BookVerse homepage with:
- Welcome message
- Navigation menu
- Feature cards

### 3. API Status
Visit: `https://your-app.railway.app/api/status`

Expected response:
```json
{
  "status": "ok",
  "environment": "production",
  "port": 12345,
  "railway": true
}
```

### 4. Test Features
- ✅ Sign up for an account
- ✅ Log in
- ✅ Browse library
- ✅ Import books from Project Gutenberg
- ✅ Upload your own books (requires login)

## 📊 Port Information

### How Ports Work on Railway

1. **Railway automatically assigns a PORT** when your service starts
2. **Railway sets the `PORT` environment variable**
3. **Your application reads `PORT`** and binds to it
4. **Railway routes traffic** to your application

### Finding Your Port

The port is displayed in:
- ✅ Railway logs: "Starting Gunicorn server on port XXXX..."
- ✅ Health endpoint: `{"port": 12345}`
- ✅ API status endpoint: `{"port": 12345}`
- ✅ Railway dashboard → Variables → `PORT`

### Important Notes

- ✅ **You don't need to set PORT manually** - Railway handles this
- ✅ **The port may change** between deployments (this is normal)
- ✅ **Your app URL stays the same** - Railway handles routing
- ✅ **The application is configured correctly** to use Railway's PORT

## 🎯 Application Features

### Available Routes

- **`/`** - Homepage
- **`/healthz`** - Health check (for Railway)
- **`/api/status`** - API status
- **`/auth/login`** - Login page
- **`/auth/signup`** - Sign up page
- **`/books`** - Book library
- **`/books/{id}`** - Book details
- **`/books/{id}/read`** - Read book (PDF viewer)
- **`/upload`** - Upload books (requires login)
- **`/import`** - Import books from Project Gutenberg

### Database Models

- **User** - User accounts
- **Book** - Books in the library
- **Subscription** - User subscription tiers
- **ReadingProgress** - Reading progress tracking

## 🐛 Troubleshooting

### Build Fails

1. Check Railway logs for errors
2. Verify `requirements.txt` is correct
3. Ensure all files are committed to GitHub
4. Check that `start.sh` has execute permissions

### Application Won't Start

1. Check Railway logs
2. Verify `SECRET_KEY` is set
3. Ensure PostgreSQL database is connected
4. Check that `DATABASE_URL` is set (should be automatic)

### Database Errors

1. Verify PostgreSQL database is added
2. Check that migrations ran (check logs)
3. Ensure `DATABASE_URL` is correct
4. Try redeploying (migrations run on startup)

### Port Issues

1. The application uses `PORT` environment variable (Railway sets this)
2. Check Railway logs for port assignment
3. Verify `start.sh` is using `${PORT:-8000}`
4. Check health endpoint for port information

## 📝 Environment Variables Reference

### Required
- **`SECRET_KEY`** - Session encryption key (you must set this)
- **`DATABASE_URL`** - PostgreSQL connection (Railway sets this automatically)
- **`PORT`** - Application port (Railway sets this automatically)

### Optional
- **`ENV`** - Environment (set to `production` for Railway)
- **`MAX_UPLOAD_MB`** - Max file upload size (default: 50)
- **`FREE_BOOK_LIMIT`** - Free tier book limit (default: 5)

## ✅ Success Checklist

Your deployment is successful when:
- ✅ Build completes without errors
- ✅ Health check returns 200 OK
- ✅ Homepage loads
- ✅ Can sign up and log in
- ✅ Can import books
- ✅ Can upload books (requires login)
- ✅ Can read books (PDF viewer works)

## 🎉 Next Steps

After successful deployment:

1. **Test all features**
2. **Create your first user account**
3. **Import some books from Project Gutenberg**
4. **Upload your own books**
5. **Share your app URL**

## 📚 Additional Resources

- **Railway Dashboard**: https://railway.app/dashboard
- **Railway Docs**: https://docs.railway.app
- **Railway Discord**: https://discord.gg/railway

---

**Your application is ready to deploy! 🚀**

Once deployed, Railway will provide you with a public URL and automatically assign a PORT to your application.

