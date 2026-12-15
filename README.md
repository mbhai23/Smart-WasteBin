# Smart WasteBin — Streamlit Hosting

## Files
- `app.py` — the existing Streamlit interface and visualization.
- `backend.py` — algorithm/backend code exported from notebook cells 0–22.
- `requirements.txt` — Streamlit dependency for cloud deployment.
- `.streamlit/config.toml` — Streamlit server configuration.

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deploy on Streamlit Community Cloud
1. Upload `app.py`, `backend.py`, and `requirements.txt` to the root of your GitHub repository.
2. Also upload the `.streamlit` folder with its `config.toml` file.
3. Commit the changes.
4. Open https://share.streamlit.io/ and sign in with GitHub.
5. Select your existing Smart WasteBin app (or create a new app).
6. Set the repository to your updated repository, branch to the branch you committed to, and Main file path to `app.py`.
7. Deploy, or use the app's Reboot option if it is already deployed.

## Important
The app and backend source were separated from the uploaded notebook. The `%%writefile app.py` notebook-only command was removed from the app file. No algorithm, simulation, route-generation, or visualization logic was intentionally changed during extraction.

The report-scope exclusion already present in the notebook is retained: `Greedy Best First + Hill Climbing` is excluded from the report comparison while the individual simulation selection remains available. The app's report comparison is limited to the 11 in-scope combinations.
