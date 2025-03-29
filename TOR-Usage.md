## Tor usage instructions
### reccomended versions: 1.1.2.2+
In order to use the flag `--use_tor`, there is some setup required.
## *Linux instructions only, for now* 
### Basic tor setup
On debian based systems, this will be
```bash
sudo apt install tor
```
Then we need to start the service
```bash
sudo systemctl start tor.service
```
If you just want to run it through tor to get around an ip block, and like manually changing the identity every time you get blocked, you can run it with `--use_tor` now
### Automatic identity changing setup (highly recommended, but optional)
#### First install dependencies
```bash
pip install stem
```
This installs the thing used to control tor through the program.<br>
#### Configure
Then, with your favorite text editor, paste the following lines into `/etc/tor/torrc`
```text
ControlPort 9051
CookieAuthentication 0
```
#### Apply changes
Run
```bash
sudo systemctl restart tor.service
```
## All done!