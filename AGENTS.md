# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single self-contained **Streamlit** demo app (`streamlit_app.py`). There is no backend, database, or external service — all ticket data is fake and held in `st.session_state`.

### Running the app

- The `streamlit` CLI installs to `~/.local/bin`, which is not on `PATH` by default. Either run it via `~/.local/bin/streamlit` or prepend `export PATH="$HOME/.local/bin:$PATH"`.
- Run in dev mode (auto-reload on file save) on port 8501:
  ```
  streamlit run streamlit_app.py --server.headless true --server.port 8501
  ```
  `--server.headless true` avoids the interactive email prompt / browser auto-open in this environment.

### Lint / test / build

- There are no automated tests, lint config, or build step in this repo. The only way to validate changes is to run the app and interact with it (create/edit a ticket, view charts) at http://localhost:8501.
