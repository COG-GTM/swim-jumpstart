# Consumer JumpStart Kit

This is a simple JMS Consumer that allows for testing the connection to SWIM Cloud Distribution Service.  It is not intended to be used for a realworld application.

The JumpStart allows you to log the message rate metrics and/or messages to the console.

## Usage

Unpack the package for your language (`.tar.gz` for Linux/macOS, `.zip` for Windows). Each package has its own README with the full configuration options; connection values come from your subscription's JumpStart tab.

```bash
# Bash on Linux (replace python with java or nodejs)
mkdir jumpstart-python && tar xzf jumpstart-python-latest.tar.gz -C jumpstart-python
```

```ps1
# Powershell on Windows
Expand-Archive jumpstart-python-latest.zip -DestinationPath jumpstart-python
```

| Package | Requires | Setup and run (from the unpacked directory) |
| :------ | :------- | :------------------------------------------ |
| Java | Java 25+ | `./bin/run -DproviderUrl=... -Dqueue=... -DconnectionFactory=... -Dusername=... -Dpassword=... -Dvpn=...` (`bin\run.bat` on Windows) |
| Node.js | Node.js 24.12+ | dependencies are bundled; `node main.js -h "tcps://HOST:55443" -q QUEUE -v VPN -u USER -p PASS` |
| Python | Python 3.12+ | `python3 -m venv .venv && . .venv/bin/activate && pip install .`, then `python3 main.py -H "tcps://HOST:55443" -q QUEUE -v VPN -u USER -p PASS` |
