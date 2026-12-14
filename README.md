# Smart WasteBin deployment package

This package contains the unchanged Python backend and Streamlit application extracted from the uploaded notebook.

Files:
- app.py: Streamlit application (original notebook app cell, with only the Jupyter %%writefile directive removed)
- backend.py: backend generated using the notebook's own backend-export logic
- requirements.txt: Python runtime dependency

Deploy with Streamlit Community Cloud:
1. Create a GitHub repository and upload these three files to its root.
2. Open https://share.streamlit.io/ and sign in with GitHub.
3. Create app, select your repository and branch.
4. Set Main file path to app.py.
5. Deploy.

No Colab, cloudflared, or notebook execution is needed after deployment.
