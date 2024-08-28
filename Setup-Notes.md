# Setup Notes

Notes on how I setup the project, for future reference

## Discord Bot
- `npm init`
- `npm i discord.js dotenv`

## API

Virtual Env
- `python -m venv .venv`
- (windows) `.venv\Scripts\activate`
  - `deactivate` to close it
- `pip install "fastapi[standard]"`
  - `[standard]` includes optional dependencies (see project pip page)
- `python -m pip freeze > requirements.txt`