# Setup Notes

Notes on how I setup the project, for future reference

## Discord Bot

Setup
- `npm init`
- `npm i discord.js dotenv`

Starting the bot: 
- `npm run start"

## API

Virtual Env
- `python -m venv .venv`
- (windows) `.venv\Scripts\activate`
  - `deactivate` to close it
- `pip install "fastapi[standard]"`
  - `[standard]` includes optional dependencies (see project pip page)
- `python -m pip freeze > requirements.txt`
- Set venv in IDE (VSCode) 
  - `CTRL+SHIFT+P`
  - "Python: Select Interpreter"
  - Select `./venv/Scripts/python.exe`

Starting the API: 
- `fastapi dev src/main.py`

## Web

Setup
- `npx create-next-app@latest`