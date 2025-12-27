uv install - terminal
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
uv init
uv venv
.venv\Scripts\activate  (Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force)

create requriements.txt file

uv add -r .\requriements.txt