# 🚂 Railway Port Configuration

## Port Information

**Railway automatically assigns a PORT to your application.** You don't need to manually configure it.

### How It Works

1. **Railway assigns a PORT** when your service starts
2. **Railway sets the `PORT` environment variable** automatically
3. **Your application reads `PORT`** from the environment
4. **Application binds to `0.0.0.0:${PORT}`** to accept connections

### Configuration

The application is configured to use the PORT environment variable in:

1. **`start.sh`** (line 40, 44):
   ```bash
   echo "Starting Gunicorn server on port ${PORT:-8000}..."
   exec gunicorn app.main:app \
       --bind 0.0.0.0:${PORT:-8000} \
   ```
   - Uses `${PORT:-8000}` which means: use PORT if set, otherwise default to 8000
   - This works perfectly for Railway (which always sets PORT)
   - Defaults to 8000 for local development

2. **`app/config.py`**:
   ```python
   PORT: int = int(os.getenv("PORT", "8000"))
   ```
   - Reads PORT from environment
   - Defaults to 8000 if not set

3. **`app/main.py`**:
   - Health check endpoint returns the port: `{"port": settings.PORT}`
   - This helps you verify which port Railway assigned

### Finding Your Port

After deployment, you can find the port in several ways:

1. **Check Railway Dashboard**:
   - Go to your service
   - Check the "Variables" tab
   - Look for `PORT` variable

2. **Check Health Endpoint**:
   - Visit: `https://your-app.railway.app/healthz`
   - Response includes: `{"ok": true, "status": "healthy", "port": <port>}`

3. **Check API Status**:
   - Visit: `https://your-app.railway.app/api/status`
   - Response includes port information

4. **Railway Logs**:
   - Check deployment logs
   - Look for: "Starting Gunicorn server on port XXXX..."

### Important Notes

- ✅ **You don't need to set PORT manually** - Railway does this automatically
- ✅ **The port may change** between deployments (Railway assigns dynamically)
- ✅ **Your app URL is always the same** - Railway handles routing
- ✅ **Health checks work automatically** - Configured in `railway.toml`

### Testing

To test that port configuration works:

1. **Deploy to Railway**
2. **Check health endpoint**: `https://your-app.railway.app/healthz`
3. **Verify port is returned** in the response
4. **Check Railway logs** to see which port was used

### Example Response

```json
{
  "ok": true,
  "status": "healthy",
  "port": 12345
}
```

The port number (e.g., 12345) is what Railway assigned to your application.

---

**Your application is configured correctly for Railway's port system! 🎉**

