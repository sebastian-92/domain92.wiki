## Usage
### Arguments
#### -h, --help
Displays the help message.
```bash
domain92 -h
```
#### -v, --version
Displays the version number
```bash
domain92 -v
```
```bash
domain92 --version
```
#### --number
Specifies the number of links to generate.
```bash
domain92 --number 5
```
This will generate 5 links.

#### --ip
Specifies the IP address to use.
```bash
domain92 --ip 192.168.1.1
```
This will use the IP address `192.168.1.1`.

#### --webhook
Specifies the webhook URL. Use "none" to not ask.
```bash
domain92 --webhook https://example.com/webhook
```
This will use the specified webhook URL.
```bash
domain92 --webhook none
```
This will not even ask you about a webhook.

#### --proxy
Specifies a custom proxy
```bash
domain92 --proxy socks5://custom.proxy:1080
```
This will use the specified custom proxy.

#### --use_tor
Uses a local tor proxy, requires tor to be installed and running to work. Automatically rotates identity if applicable.
```bash
domain92 --use_tor
```
If the control port on 9051 is not open, identity will not be rotated.
See [TOR usage](https://github.com/sebastian-92/domain92/wiki/TOR-Usage) for instructions.
#### --silent
Suppresses output other than showing the captchas.
```bash
domain92 --silent
```
This will suppress all output except for captchas.

#### --outfile
Specifies the output file for the domains (default is "domainlist.txt").
```bash
domain92 --outfile output.txt
```
This will save the output to `output.txt`.

#### --type
Specifies the type of record to make (default is "A").
```bash
domain92 --type AAAA
```
This will create an AAAA record.

#### --pages
Specifies the range of pages to scrape (default is the first ten).
```bash
domain92 --pages 3-5
```
This will scrape pages 3 to 5.
```bash
domain92 --pages 6
```
This will scrape the first six pages
```bash
domain92 --pages 14-17,6,43-43
```
This will scrape pages 14 to 17, 1 to 6, and page 43.

#### --subdomains
Specifies a comma-separated list of subdomains to use (default is random).
```bash
domain92 --subdomains sub1,sub2,sub3
```
This will use the specified subdomains.

#### --auto
Uses Tesseract to automatically solve the captchas.
```bash
domain92 --auto
```
This will use Tesseract to automatically solve captchas.

## ip blocked?
if you are IP blocked, it will come up with an error along the lines of "Username and password invalid" immediately after activating the account, while trying to log in.
- use `--proxy` with a socks5 proxy to avoid this, or set up `--use_tor`

## removed/deprecated commands
## --use_proxy (<1.1.1)
Used to be required for --proxy, is no longer required.