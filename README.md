CitySense

This repository contains a Django site with a small Flask microservice for AI/chat under `citysense/ai_service`.

Structure (top-level of repo):
- `citysense/` - Django project and apps
- `citysense/ai_service/` - Flask microservice for chat and data lookups
- `citysense/map/data/` - canonical CSV datasets used by the app

Quick start (development):
1. Install Python 3.11+.
2. Create and activate a venv in `citysense/ai_service`:
   ```powershell
   cd citysense/ai_service
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. Start the Flask service:
   ```powershell
   python app.py
   ```

See `citysense/ai_service/README.md` for microservice-specific instructions.

License: add your license here before publishing publicly.
