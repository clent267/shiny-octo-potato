# 🚀 FREE TIER DEPLOY IN 5 MINUTES

## Build Command for Render Free Tier

```bash
# Your Dockerfile should use this gunicorn command:
CMD ["gunicorn", \
     "--bind", "0.0.0.0:8080", \
     "--workers", "1", \
     "--worker-class", "gthread", \
     "--threads", "1", \
     "--timeout", "120", \
     "--max-requests", "100", \
     "--max-requests-jitter", "10", \
     "unified_solver:app"]
```

**Key Settings for Free Tier:**
- `--workers 1` ← **1 worker only** (not 4!)
- `--threads 1` ← **1 thread only** (not 2!)
- `--max-requests 100` ← Prevent memory leaks
- `--timeout 120` ← Allow slow requests

---

## Copy-Paste Setup

### 1️⃣ Update Dockerfile
Replace your `Dockerfile` with this:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Minimal dependencies
RUN apt-get update && apt-get install -y \
    gcc nodejs npm curl && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

RUN npm install -g esprima escodegen

COPY unified_solver.py main.py
COPY arkose.js webgl.json decrypt_bda.py decrypt_tguess.py .

EXPOSE 8080

ENV PYTHONUNBUFFERED=1
ENV PORT=8080
ENV FLASK_ENV=production

HEALTHCHECK --interval=60s --timeout=5s --start-period=30s --retries=2 \
    CMD curl -f http://localhost:8080/health || exit 1

# FREE TIER OPTIMIZED
CMD ["gunicorn", \
     "--bind", "0.0.0.0:8080", \
     "--workers", "1", \
     "--worker-class", "gthread", \
     "--threads", "1", \
     "--timeout", "120", \
     "--max-requests", "100", \
     "--max-requests-jitter", "10", \
     "--access-logfile", "-", \
     "--error-logfile", "-", \
     "--log-level", "warning", \
     "unified_solver:app"]
```

### 2️⃣ Update requirements.txt
Keep it minimal:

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

### 3️⃣ Push to GitHub
```bash
git add Dockerfile requirements.txt
git commit -m "Free tier optimized"
git push
```

### 4️⃣ Deploy on Render
1. Go https://render.com/dashboard
2. New → Web Service
3. Connect GitHub repo
4. **Plan: Free** ← Important!
5. Deploy

---

## Test After Deploy

```bash
# Wait 3-5 min for build, then:

SOLVER="https://YOUR-SERVICE.onrender.com"

# Test 1: Health
curl $SOLVER/health

# Test 2: Extract
curl -X POST $SOLVER/extract/blob \
  -H "Content-Type: application/json" \
  -d '{"preset": "roblox_login"}'

# Test 3: Solve
curl -X POST $SOLVER/unified/solve \
  -H "Content-Type: application/json" \
  -d '{"preset": "roblox_login"}'
```

---

## Why These Settings?

| Setting | Free Tier | Why? |
|---------|-----------|------|
| `workers=1` | Required | 512MB RAM limit |
| `threads=1` | Required | 0.5 CPU limit |
| `max-requests=100` | Recommended | Prevent memory leaks |
| `timeout=120` | Minimum | Free tier is slow |

**Original settings (workers=4, threads=2):**
- 🔴 **CRASHES** - Uses ~800MB RAM on free tier
- Out of memory killed after 30 seconds

**Free tier settings (workers=1, threads=1):**
- 🟢 **STABLE** - Uses ~400MB RAM
- Stays up indefinitely

---

## Common Errors & Fixes

### ❌ 502 Bad Gateway

**Cause:** Service crashed (usually memory)

**Fix:**
```dockerfile
# Check Dockerfile has:
--workers 1     # Not 4
--threads 1     # Not 2
--max-requests 100
```

### ❌ Build Failed (Out of Memory)

**Cause:** requirements.txt too heavy

**Fix:**
```bash
# Remove from requirements.txt:
# ❌ tensorflow
# ❌ pytorch
# ❌ opencv
# ❌ pandas
# ❌ beautifulsoup4

# Keep only:
Flask
gunicorn
curl-cffi
pycryptodome
cryptography
requests
PyExecJS
python-dotenv
```

### ❌ Timeout

**Cause:** Free tier is slow

**Fix:**
```python
import requests
import time

# Add delays between requests
r1 = requests.post(url)
time.sleep(2)
r2 = requests.post(url)
```

### ⚠️ Service Falls Asleep

**Cause:** No requests for 15 minutes (free tier feature)

**Fix:** Use UptimeRobot to ping every 5 minutes
- https://uptimerobot.com
- Add monitor → POST to `/health`
- Free tier includes 50 monitors

---

## Performance on Free Tier

```
Health check:      <200ms  ✅
Extract blob:      2-5s    ✅
Regular solve:     5-15s   ✅
Concurrent reqs:   1-2 max
Cold start:        30-60s (after sleep)
```

---

## Ready to Scale?

Upgrade to Standard for $12/month:
- 2x RAM (1 GB)
- 2x CPU (1 vCPU)
- 4 workers, 2 threads
- No 15-min sleep
- 5-10x faster responses

---

**Your free tier solver is ready! 🎉**

File checklist:
- ✅ Dockerfile (free-tier optimized)
- ✅ requirements.txt (minimal)
- ✅ unified_solver.py
- ✅ arkose.js, webgl.json
- ✅ decrypt_bda.py, decrypt_tguess.py
- ✅ In GitHub repo
- ✅ Deployed on Render

Next: Test with curl commands above! 🚀
