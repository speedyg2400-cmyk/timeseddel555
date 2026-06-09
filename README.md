# Containercare Time

Digital timeseddel til Mike Bondesen / Containercare.

## Lokal test
```bash
pip install -r requirements.txt
python app.py
```
Åbn: http://localhost:5000

## Render
1. Upload alle filer til GitHub.
2. Opret **New Web Service** på Render fra dit GitHub repo.
3. Build command: `pip install -r requirements.txt`
4. Start command: `gunicorn app:app --bind 0.0.0.0:$PORT`
5. Tilføj disk:
   - Name: `containercare-data`
   - Mount path: `/var/data`
   - Size: 1 GB
6. Tilføj Environment Variable:
   - `DATA_DIR=/var/data`
   - `SECRET_KEY=` en valgfri lang hemmelig tekst

## Vigtige sider
- `/` registrering
- `/history` historik
- `/backup` download SQLite backup
- `/healthz` Render health check

## Lønperiode
Appen bruger automatisk lønperioder fra den 21. til den 20. i næste måned.
