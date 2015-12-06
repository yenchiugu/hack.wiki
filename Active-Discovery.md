# Masscan
## Installation
```
apt-get install git gcc make libpcap-dev
git clone https://github.com/robertdavidgraham/masscan.git /opt/masscan
make
make install
```
## Start
```
 ./masscan -p0-65535 --rate 150000 192.168.2.0/24 -oL output.tx
```