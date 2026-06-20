# 🚀 Deploy Unified Solver on Render FREE TIER

## ⚠️ Key Differences: Free vs Standard

| Feature | Free Tier | Standard |
|---------|-----------|----------|
| **RAM** | 512 MB | 1 GB |
| **CPU** | 0.5 vCPU (shared) | 1 vCPU |
| **Cost** | **$0/month** | $12/month |
| **Concurrent Requests** | ~1-2 | ~5-10 |
| **Workers** | 1 | 4 |
| **Threads** | 1 | 2 |
| **Sleep Duration** | ⚠️ 15 min inactivity | None |
| **Builds/month** | Unlimited | Unlimited |

---

## 📋 Requirements Check

Before deploying, make sure you have:

```
✅ GitHub account (free tier)
✅ Render account (free tier)
✅ All required files in repo:
   - unified_solver.py (rename to main.py in Dockerfile)
   - arkose.js
   - webgl.json
   - decrypt_bda.py
   - decrypt_tguess.py
   - requirements.txt
   - Dockerfile (use optimized version below)
```

---

## 🔧 Optimized Dockerfile for Free Tier

Use **Dockerfile-free-tier** (provided) instead of the standard one.

### Key Optimizations:

```dockerfile
# ❌ ORIGINAL (4 workers × 2 threads = CRASHES on free tier)
CMD ["gunicorn", "--workers", "4", "--threads", "2", ...]

# ✅ OPTIMIZED FOR FREE TIER (1 worker × 1 thread = 512MB safe)
CMD ["gunicorn", "--workers", "1", "--threads", "1", ...]
```

### Memory Breakdown

| Component | Usage |
|-----------|-------|
| Python Runtime | ~80-100 MB |
| Flask + Dependencies | ~150-200 MB |
| Per Worker | ~80-100 MB |
| Per Thread | ~50-80 MB |
| Buffer/Cache | ~30-50 MB |
| **TOTAL** | **~400-500 MB** ✅ |

---

## 📦 Optimized requirements.txt

Make sure your `requirements.txt` has:

```txt
Flask==2.3.0
gunicorn==21.2.0
curl-cffi==0.5.8
pycryptodome==3.18.0
cryptography==41.0.0
requests==2.31.0
PyExecJS==1.5.1
python-dotenv==1.0.0
```

❌ **Avoid adding heavy packages like:**
- TensorFlow
- PyTorch
- OpenCV
- Pandas

---

## 🚀 Step-by-Step Deployment

### Step 1: Prepare GitHub Repository

```bash
# 1. Clone your repo
git clone https://github.com/YOUR_USERNAME/your-solver-repo.git
cd your-solver-repo

# 2. Organize files
ls -la
# Required files:
# - unified_solver.py (or rename to main.py)
# - arkose.js
# - webgl.json
# - decrypt_bda.py
# - decrypt_tguess.py
# - requirements.txt
# - Dockerfile (or Dockerfile-free-tier)

# 3. Rename Dockerfile
cp Dockerfile-free-tier Dockerfile

# 4. Commit
git add Dockerfile requirements.txt
git commit -m "Optimize for Render free tier"
git push origin main
```

---

### Step 2: Deploy on Render

1. **Go to https://render.com/dashboard**

2. **Click: New → Web Service**

3. **Connect GitHub Repo**
   - Select your repo
   - Click "Connect"

4. **Configure Service**
   ```
   Name:                  unified-solver
   Environment:           Docker
   Region:                Oregon (or closest to you)
   Plan:                  Free ⭐
   Auto-deploy:           Yes
   ```

5. **Click Deploy**
   - Watch the build logs
   - Should take 3-5 minutes

6. **Get Your URL**
   - After deployment: `https://unified-solver-xxxx.onrender.com`

---

## ✅ Test Deployment

### Test 1: Health Check
```bash
curl https://unified-solver-xxxx.onrender.com/health

# Expected response:
{
  "status": "healthy",
  "service": "unified-funcaptcha-solver",
  "stats": {...}
}
```

### Test 2: Extract Blob
```bash
curl -X POST https://unified-solver-xxxx.onrender.com/extract/blob \
  -H "Content-Type: application/json" \
  -d '{"preset": "roblox_login"}'

# Expected: blob_data + success: true
```

### Test 3: Full Unified Solve
```bash
curl -X POST https://unified-solver-xxxx.onrender.com/unified/solve \
  -H "Content-Type: application/json" \
  -d '{"preset": "roblox_login"}'

# Expected: task_id + blob + success: true
```

---

## ⚙️ Configuration for Free Tier

### Environment Variables (Optional)

In Render dashboard, set these environment variables:

```
PYTHONUNBUFFERED=1
FLASK_ENV=production
PORT=8080
WORKERS=1
THREADS=1
```

### Request Limits

For free tier, limit your requests:

```python
# Recommended: Max 1-2 concurrent requests
# If hitting limits, add delay between requests

import time
import requests

SOLVER = "https://unified-solver-xxxx.onrender.com"

# Add delay to avoid overwhelming free tier
response = requests.post(f"{SOLVER}/unified/solve", json={"preset": "roblox_login"})
time.sleep(2)  # 2 second delay
```

---

## 🛑 Common Free Tier Issues & Fixes

### Issue 1: Build Fails ("Out of Memory")

**Problem:**
```
ERROR: build step failed: step exited with non-zero status: 137
```

**Solution:**
- Check Dockerfile uses optimized version
- Remove heavy packages from requirements.txt
- Ensure you're using `--no-cache-dir` in pip install

**Test:**
```dockerfile
RUN pip install --no-cache-dir -r requirements.txt  # ✅ GOOD
RUN pip install -r requirements.txt                  # ❌ BAD
```

---

### Issue 2: Service Crashes After Deploy ("502 Bad Gateway")

**Problem:**
```
502 Bad Gateway
```

**Causes & Solutions:**

1. **Workers too high**
   ```dockerfile
   # ❌ BAD for free tier
   CMD ["gunicorn", "--workers", "4", ...]
   
   # ✅ GOOD for free tier
   CMD ["gunicorn", "--workers", "1", ...]
   ```

2. **Missing dependencies**
   - Check requirements.txt is complete
   - Verify arkose.js is present
   - Check webgl.json exists

3. **Port not set**
   ```dockerfile
   EXPOSE 8080
   ENV PORT=8080
   ```

**Debug:**
```bash
# Check logs in Render dashboard
# Logs tab → View full logs
# Look for "ImportError" or "ModuleNotFoundError"
```

---

### Issue 3: Service Keeps Restarting ("Crashed")

**Problem:**
```
Service crashed. Check logs.
```

**Solutions:**

1. **Memory leak** - Add max-requests to gunicorn
   ```dockerfile
   CMD ["gunicorn", \
        "--max-requests", "100", \
        "--max-requests-jitter", "10", \
        ...]
   ```

2. **Infinite loop in code** - Check unified_solver.py for while True loops

3. **Too many threads** - Reduce to 1 thread

**Check logs:**
```
Render Dashboard → Logs → Look for:
- MemoryError
- Segmentation fault
- Max retries exceeded
```

---

### Issue 4: Slow Response / Timeout

**Problem:**
```
Request timeout after 120 seconds
```

**Causes:**
- Free tier CPU is very slow (0.5 vCPU shared)
- Network latency
- Arkose API slow
- Too many concurrent requests

**Solutions:**

1. **Add proxy to avoid rate limiting**
   ```python
   response = requests.post(
       f"{SOLVER}/unified/solve",
       json={
           "preset": "roblox_login",
           "proxy": "http://proxy:port"
       }
   )
   ```

2. **Increase timeout in Python client**
   ```python
   import requests
   requests.post(url, json=data, timeout=300)  # 5 minutes
   ```

3. **Wait longer between requests**
   ```python
   import time
   for i in range(5):
       requests.post(url)
       time.sleep(3)  # 3 second delay
   ```

---

### Issue 5: Service Falls Asleep (No Requests for 15 min)

**⚠️ Free Tier Feature:**
- Service stops after 15 minutes of inactivity
- Takes 30 seconds to wake up
- Shows "503 Service Unavailable"

**Solution:**
```python
import requests
import threading
import time

SOLVER = "https://unified-solver-xxxx.onrender.com"

# Keep-alive: ping health endpoint every 10 minutes
def keep_alive():
    while True:
        try:
            requests.get(f"{SOLVER}/health", timeout=5)
            print("✅ Keep-alive ping")
        except:
            pass
        time.sleep(600)  # Every 10 minutes

# Run in background
thread = threading.Thread(target=keep_alive, daemon=True)
thread.start()
```

Or use UptimeRobot (free):
- https://uptimerobot.com
- Set to ping `/health` every 5 minutes
- Free tier includes 50 monitors

---

## 📊 Performance Expectations

### On Free Tier

| Operation | Time | Notes |
|-----------|------|-------|
| **Cold start** | 30-60s | First request after sleep |
| **Health check** | <100ms | Simple response |
| **Blob extraction** | 2-5s | Network dependent |
| **Regular solve** | 5-15s | Slower CPU |
| **Suppressed solve** | 10-30s | Image processing |
| **Concurrent requests** | 1-2 max | Will queue others |

### Comparison: Free vs Standard

```
Free Tier:      ████░░░░░░ (40% of Standard speed)
Standard:       ██████████ (100% baseline)
```

**Tip:** If you need production speed, upgrade to Standard ($12/month) later.

---

## 💡 Pro Tips for Free Tier

### 1. **Batch Requests**
Instead of making requests one-by-one, create multiple tasks and poll together:

```python
import requests
import time

SOLVER = "https://solver.onrender.com"

# Create 3 tasks quickly
tasks = []
for i in range(3):
    task = requests.post(
        f"{SOLVER}/unified/solve",
        json={"preset": "roblox_login"}
    ).json()
    tasks.append(task["task_id"])
    time.sleep(1)  # Space them out

# Poll all together
for task_id in tasks:
    while True:
        result = requests.get(f"{SOLVER}/solve/status/{task_id}").json()
        if result["status"] == "completed":
            print(f"✅ {task_id}: {result['token']}")
            break
        time.sleep(1)
```

### 2. **Use Uptime Robot**
Free monitoring + keep-alive pings:
```
https://uptimerobot.com
- Create account
- Add monitor: POST to /health
- Interval: 5 minutes
- Never sleep again! ✨
```

### 3. **Cache Results**
Don't re-solve if you already have a token:

```python
import json
import time

CACHE_FILE = "token_cache.json"

def get_cached_token(sitekey, max_age=300):
    """Get token from cache if <5 min old"""
    try:
        with open(CACHE_FILE) as f:
            cache = json.load(f)
            if cache.get("sitekey") == sitekey:
                age = time.time() - cache["timestamp"]
                if age < max_age:
                    return cache["token"]  # Still valid!
    except:
        pass
    return None

def cache_token(sitekey, token):
    """Save token to cache"""
    with open(CACHE_FILE, "w") as f:
        json.dump({
            "sitekey": sitekey,
            "token": token,
            "timestamp": time.time()
        }, f)
```

### 4. **Reduce Image Size**
Keeps build fast, deployment faster:

```dockerfile
# ✅ Optimized (small image)
FROM python:3.11-slim
RUN pip install --no-cache-dir -r requirements.txt

# ❌ Heavy (slow builds)
FROM python:3.11
RUN apt-get install -y build-essential
RUN pip install -r requirements.txt  # With cache
```

---

## 🔄 Upgrade to Standard (If Needed)

When you outgrow free tier:

1. **Go to Render Dashboard**
2. **Select your service**
3. **Settings → Plan → Change to Standard**
4. **Pay $12/month for:**
   - 1 GB RAM (2x more)
   - 1 vCPU (2x faster)
   - 4 workers × 2 threads
   - No 15-minute sleep
   - Better performance

---

## 📝 Deployment Checklist

```
Before deploying:
☐ Files in GitHub repo:
  ☐ unified_solver.py (or main.py)
  ☐ arkose.js
  ☐ webgl.json
  ☐ decrypt_bda.py
  ☐ decrypt_tguess.py
  ☐ requirements.txt
  ☐ Dockerfile (free-tier version)

Deploy:
☐ Connect GitHub to Render
☐ Set Plan: Free
☐ Click Deploy
☐ Wait 3-5 minutes

Test:
☐ GET /health → returns 200
☐ POST /extract/blob → returns blob
☐ POST /unified/solve → returns task_id
☐ GET /solve/status/{id} → returns status

Monitor:
☐ Check Render logs regularly
☐ Monitor stats endpoint
☐ Set up UptimeRobot for keep-alive
☐ Track errors in logs
```

---

## 🆘 Need Help?

**Quick Checklist:**

1. **Build fails?**
   - Check requirements.txt for bloat
   - Verify Dockerfile uses `--no-cache-dir`
   - Look for dependency conflicts

2. **502 Bad Gateway?**
   - Check Render logs for ImportError
   - Verify all files present
   - Ensure WORKERS=1, THREADS=1

3. **Timeout/Slow?**
   - This is normal on free tier
   - Add delays between requests
   - Use proxy if rate limited
   - Consider upgrading to Standard

4. **Service keeps crashing?**
   - Reduce max requests per worker
   - Check for infinite loops
   - Monitor memory usage

---

**Your unified solver is ready to go! 🚀**

Free tier works great for:
- ✅ Personal projects
- ✅ Testing/development
- ✅ Low-traffic applications
- ✅ Hobby use

Standard tier needed for:
- ✅ Production traffic
- ✅ <2 second response times
- ✅ Always-on (no sleep)
- ✅ Multiple concurrent users
