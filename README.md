# Rollout Calendar v2-root3

**Why this build exists:** Buttons sometimes didn’t work because the app waited for the database to open before wiring events. If storage was blocked (common on Chrome when opening a file directly), nothing attached.

**Fixes**
- UI **binds immediately**; buttons respond even if DB is slow/denied.
- Safer HTML escaping (prevents silent JS crashes).
- Clear message if storage is blocked (run a tiny local server or deploy to Vercel).

**Deploy**
- Best: push to GitHub → import on Vercel (static, no build).
- Local quick run: `python3 -m http.server` then visit http://localhost:8000

