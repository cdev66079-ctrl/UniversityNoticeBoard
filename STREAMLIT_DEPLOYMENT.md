# Streamlit deployment

The Streamlit entry point is [streamlit_app.py](streamlit_app.py). It uses the
existing MySQL database and media folders.

## Local setup

```bash
python -m pip install -r requirements.txt

export DB_HOST=127.0.0.1
export DB_PORT=3306
export DB_NAME=university_notice_board
export DB_USER=root
export DB_PASSWORD="your-password"

streamlit run streamlit_app.py
```

Open the URL printed by Streamlit (normally `http://localhost:8501`).

For Streamlit Cloud, create a new app with:

- Repository: this repository
- Branch: `main`
- Main file path: `streamlit_app.py`
- Python packages: installed from `requirements.txt`

Add the database values from `.streamlit/secrets.toml.example` under the app's
**Settings -> Secrets** section. The secrets must be available to the MySQL
server from the cloud host.

Import `university_notice_board_backup.sql` into the database first if the
database has not been created. Uploads are stored in `assets/notices` and
`media/community`; persistent storage must therefore be configured on the
hosting platform or attachments may disappear when the app restarts.
