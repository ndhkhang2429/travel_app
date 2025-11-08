## Install Python
[Google](https://www.python.org/downloads/release/python-31210/)

## ⚙️ Installation

```bash
git clone https://github.com/ndhkhang2429/travel_app.git
pip install -r requirements.txt
#if you installed Python but forgot to add it to PATH
#find folder "scrips" contains folder "pip" in C:\Users\[User_Name]\AppData\Local\Programs\Python\Python[Version]\Scripts
Press the Windows key, type "Edit the system environment variables" and open it.
In the System Properties window, click "Environment Variables...".
Under "System variables", find and select the variable named Path, then click "Edit...".
Click "New" and paste the two paths you found in step 1 (one for the main Python folder, one for the Scripts folder).
Click "OK" on all windows to save.
Restart your PowerShell window (close and reopen) for the changes to take effect.
pip install streamlit
```
## FireBase
In folder travel_app
New folder with name .streamlit
In .streamlit
New file secrets.toml
[Google](https://firebase.google.com/?gclsrc=aw.ds&gad_source=1&gad_campaignid=20100026061&gbraid=0AAAAADpUDOi6MrPBXqtj-yPkBRJH_C8-b&gclid=CjwKCAiAzrbIBhA3EiwAUBaUdWivbD4zODw6Ot8LxKCDahLdZrbDNQx6iqZHaaHQ8aWAlYhPkE_eWBoCy7oQAvD_BwE)
You create a new firebase project
In build, you add authentication(able mail),firestore database and realtime database
In project overview, you add app
In project setting, in general, you find config, you copy in config for [firebase_client]
In service accounts, you generate new private key, you have new file, in new file copy code for [firebase_admin]


## Ollama
Colab
[Google](https://colab.research.google.com/)
New notebook
Upload ollama_pinggy.ipynb to Colab
Run all
Finish run
In cell 3, you write ssh -p 443 -R0:localhost:11434 qr@a.pinggy.io
You have link pinggy, you copy then past in host in app.py


## ▶️ Run

```bash
streamlit run app.py
```

