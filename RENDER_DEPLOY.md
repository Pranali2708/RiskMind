# RiskMind Deployment on Render

This guide provides complete instructions for deploying RiskMind (frontend + backend + database) to Render.

## Prerequisites

1. **GitHub Account** - Render deploys from GitHub repositories
2. **Render Account** - Sign up at https://render.com (free tier available)
3. **API Keys** - Prepare your AI provider keys (Google Gemini recommended - FREE)

## Step 1: Push Code to GitHub

Ensure your code is in a GitHub repository:

```bash
git init
git add .
git commit -m "Initial commit: RiskMind deployment-ready"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

## Step 2: Create Render Account & Connect GitHub

1. Go to https://render.com and sign up
2. Click **"Dashboard"** after signup
3. Click **"GitHub"** under "Connect account"
4. Authorize Render to access your GitHub repositories
5. Select the repository with RiskMind code

## Step 3: Deploy Using render.yaml

### Option A: One-Click Deploy (Recommended)

Render will automatically detect `render.yaml` and deploy all services:

1. In Render Dashboard, click **"New +"**
2. Select **"Blueprint"**
3. Select your GitHub repository
4. Name it (e.g., `riskmind-production`)
5. Click **"Apply"**

Render will automatically create:
- ✅ PostgreSQL database (`riskmind-db`)
- ✅ Backend API service (`riskmind-api`)
- ✅ Frontend static site (`riskmind-web`)

### Option B: Manual Setup

If render.yaml auto-detection fails, manually create each service:

#### 1. Create Database

1. Go to Dashboard → **"New +"** → **"PostgreSQL"**
2. Name: `riskmind-db`
3. User: `riskmind_user` (default)
4. Database: `riskmind`
5. Region: **Ohio** (free tier)
6. Plan: **Free**
7. Click **"Create Database"**

Wait for database to be ready. Copy the **Internal Database URL** from settings.

#### 2. Create Backend Service

1. Go to Dashboard → **"New +"** → **"Web Service"**
2. Select your GitHub repository
3. **Configuration:**
   - Name: `riskmind-api`
   - Environment: **Python 3**
   - Build Command: `pip install -r backend/requirements.txt`
   - Start Command: `cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT`
   - Region: **Ohio**
   - Plan: **Free**

4. **Environment Variables:**
   - `APP_ENV` = `production`
   - `DATABASE_URL` = (paste the database internal URL from Step 1)
   - `GOOGLE_API_KEY` = your Google API key (copy from backend/.env)
   - `OPENAI_API_KEY` = (if using OpenAI)
   - `ANTHROPIC_API_KEY` = (if using Anthropic)
   - `GEMINI_MODEL` = `gemini-2.0-flash-lite`

5. Click **"Create Web Service"**

**Note:** First deployment takes 5-10 minutes. Backend will be available at `https://riskmind-api.onrender.com` (Render will show you the URL).

#### 3. Create Frontend Service

1. Go to Dashboard → **"New +"** → **"Static Site"**
2. Select your GitHub repository
3. **Configuration:**
   - Name: `riskmind-web`
   - Build Command: `cd frontend && npm install && npm run build`
   - Publish Directory: `frontend/dist`
   - Region: **Ohio**
   - Plan: **Free**

4. **Environment Variables:**
   - `VITE_API_URL` = `https://riskmind-api.onrender.com` (use your backend API URL from Step 2)

5. Click **"Create Static Site"**

Frontend will be available at `https://riskmind-web.onrender.com`

## Step 4: Configure & Test

### Update Backend Environment Variables

1. Go to **`riskmind-api`** service
2. Click **"Environment"** on the left
3. For `DATABASE_URL`:
   - Use the Internal Database URL (only accessible from Render services)
   - Format: `postgresql://riskmind_user:PASSWORD@host:5432/riskmind`

4. Update `FRONTEND_URL`:
   - Set to `https://riskmind-web.onrender.com`

### Verify CORS is Working

1. Visit your frontend: `https://riskmind-web.onrender.com`
2. Open browser DevTools (F12) → Console
3. Should see no CORS errors
4. If you get CORS error, check backend environment variable `FRONTEND_URL` is correct

## Step 5: Next Steps

### Database Migration (if needed)

If using PostgreSQL, you may need to initialize the database:

1. Go to **`riskmind-api`** service → **"Shell"**
2. Run migration script (if you have one)

### Logs & Debugging

- **Backend Logs:** `riskmind-api` → Logs (view startup messages)
- **Frontend Logs:** `riskmind-web` → Logs
- **Database Logs:** `riskmind-db` → Logs

### Stopping Services

- Backend: Backend Auto-spins down after 15 min of inactivity (free tier)
- Frontend: Always running (static files cached globally)
- Database: Always running (subscription continues if you delete service)

### Scaling

When ready for production (beyond free tier):

1. Go to each service → **"Settings"** → **"Plan"**
2. Upgrade from `Free` to `Starter` (~$10-15/month per service)
3. You get:
   - Higher request limits
   - No auto-spin-down
   - 3 GB RAM options
   - Custom domains with SSL

## Troubleshooting

### Backend won't start

**Check logs:**
- Services → `riskmind-api` → Logs
- Look for Python errors or missing dependencies

**Common issues:**
- Missing environment variables (check `APP_ENV`, `GOOGLE_API_KEY`)
- Database not ready (wait 2 minutes after creation)
- Port conflict (should use `$PORT` variable)

### Frontend shows blank page

**Check:**
1. Browser console (F12) - any JavaScript errors?
2. Network tab - is API call connecting? Check URL matches backend
3. `VITE_API_URL` environment variable is set correctly

### API calls return 403/CORS errors

**Fix:**
1. Backend → Environment → Check `FRONTEND_URL` = `https://riskmind-web.onrender.com`
2. Frontend → Environment → Check `VITE_API_URL` = `https://riskmind-api.onrender.com`
3. Redeploy both services after changes

### Database connection fails

**Check:**
1. Database → "Info" tab - get the "Internal Database URL"
2. Backend → Environment → `DATABASE_URL` = internal URL (starts with `postgresql://internal-...`)
3. Backend → Redeploy

## Free Tier Limits

- **Backend:** 0.5 CPU, 512 MB RAM, auto-sleeps after 15 min inactive
- **Frontend:** Global CDN, instant deploys
- **Database:** 256 MB size limit, auto-stops after 7 days paid instance if not upgraded

For production, upgrade to Starter plan ($7-12/month each service).

## Custom Domain

1. Go to service → **"Settings"** → **"Custom Domains"**
2. Add your domain (e.g., `riskmind.example.com`)
3. Point DNS to Render (instructions in the UI)
4. SSL certificate auto-installed

## Support

- Render Docs: https://docs.render.com
- RiskMind GitHub Issues: [your repo]
- Status: https://status.render.com
