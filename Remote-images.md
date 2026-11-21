[Guide home](https://github.com/fenghansen/WebCompare/wiki/English) · [简体中文](https://github.com/fenghansen/WebCompare/wiki/Remote-images-zh)

## Open remote images from the desktop app

Start Personal on your computer and open SSH management in the file picker. Add the server hostname or an alias from your SSH config. Choose your SSH agent, a key, or a password. On the first connection, verify the host fingerprint with the server administrator before trusting it.

Select the server in the source menu and enter the absolute path to your results, such as `/data/experiments/run-03`. Select images from the thumbnails and compare them just as you would local files. The remote host only needs to accept SSH connections.

## Run the workbench on the server

If you prefer to run the comparison service beside your results, use Python 3.12 or later in your own directory on the server:

```sh
git clone https://github.com/fenghansen/WebCompare.git
cd WebCompare
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -c requirements.lock .
webcompare serve --host 127.0.0.1 --port 7865
```

Leave the service running. Open a separate terminal on your own computer:

```sh
ssh -N -L 7865:127.0.0.1:7865 user@server
```

Visit `http://127.0.0.1:7865` in your browser. The picker's local source now refers to the server's disk.

Personal is password-free by default. Binding to `0.0.0.0` lets anyone who can reach the port read files accessible to the service account. For a shared workspace, Server mode offers local accounts and guest access.
