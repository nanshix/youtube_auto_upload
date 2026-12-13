# this folder
hey claude
this folder is for python scripts to upload youtube videos

# base dir
/srv/x/vb/autoupload/youtube

# do
feel free to update this file if u need to remember some thing

# notes (claude)
 - check channel first: `venv/bin/python upload.py --whoami`
 - upload: `venv/bin/python upload.py --meta meta.yml` (fields in meta.example.yml)
 - token.json is signed in to ADevOpsEngineer (UCNMkkS3ADBC_MvaDs6Z_fZA); if the login expires, the script opens the browser to sign in again
 - if a system python upgrade breaks venv: `python3 -m venv venv && venv/bin/python -m pip install -r requirements.txt`
 - playlist names must match exactly, otherwise a new playlist is created
