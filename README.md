# AGA Grading — Full Site V4 (Render-ready)

Features:
- AI pre-check (Render-friendly heuristic)
- Orders -> cert numbers, hashed cert URLs
- QR PNGs, label PNGs, certificate PDFs
- SQLite (local file on free plan; override DB_PATH if using a mounted disk)
- Live stats API + homepage ticker
- Recently Graded grid
- Pop Report with heatmap coloring
- Registry page + API
- Submit Again autofill
- Health endpoint `/health`

Deploy:
1. Push to a new repo.
2. Render Web Service → connect repo.
3. Build: `pip install -r requirements.txt`
4. Start: `gunicorn app:app`
5. Free plan: uses `aga.db` in project folder. For persistence, set DB_PATH to `/data/aga.db` and attach a Render Disk.

Assets:
- Replace `static/img/card1..4.jpg` with your rotation cards.
- PDFs/labels/QR store under `static/certs|labels|qrcodes`.
