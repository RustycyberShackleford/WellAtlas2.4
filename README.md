# WellAtlas 2.4 (SQLite)

- Map homepage with MapTiler (env `MAPTILER_KEY`) or OSM fallback
- "Find Sites Near Me" (centers map on your location)
- Customer → Site → Job
- Soft Delete + Deleted tab with **Restore** and **Delete permanently**
- Auto-seed demo data on first run only (5 presidents × 10 sites × 4 jobs each)
- SQLite stored in `wellatlas.db` (persists until the Render instance is redeployed)

## Render
**Build**: `pip install -r requirements.txt`  
**Start**: (auto from Procfile) `web: gunicorn -w 2 -k gthread -t 120 -b 0.0.0.0:$PORT app:app`

Optional env:
- `MAPTILER_KEY=<your key>`
- `FLASK_SECRET_KEY=<anything>`

## Notes
- SQLite is fine for demo. On redeploys, data may reset (Render free). Seeding fills again.
- When ready for PostgreSQL, set `DATABASE_URL` and update SQLAlchemy URI accordingly.
