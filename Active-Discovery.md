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

# HTTPScreenShot
## Installation
```
pip install selenium
git clone https://github.com/breenmachine/httpscreenshot.git /opt/httpscreenshot
cd /opt/httpscreenshot/
chmod +x install-dependencies.sh && ./install-dependencies.sh

----masshttp.sh
#!/bin/sh

/opt/masscan/bin/masscan -p80,443 -iL networks.txt -oG http.gnmap --rate 100000
mkdir httpscreenshots
cd httpscreenshots
python /opt/httpscreenshot/httpscreenshot.py -i ../http.gnmap -p -t 30 -w 50 -a -vH -r 1
python /opt/httpscreenshot/httpscreenshot.py -i ../http.gnmap -p -t 10 -w 10 -a -vH
cd ..
python screenshotClustering/cluster.py -d httpscreenshots/

```
## Start
```
/opt/httpscreenshot# ./masshttp.sh 

Starting masscan 1.0.3 (http://bit.ly/14GZzcT) at 2015-12-08 09:47:50 GMT
 -- forced options: -sS -Pn -n --randomize-hosts -v --send-eth
Initiating SYN Stealth Scan
Scanning 1 hosts [2 ports/host]
mkdir: cannot create directory ‘httpscreenshots’: File exists                
Nmap version detection not used! Discovery module may miss some hosts!
[+] 0 URLs remaining
[+] Saving: http%3A%2F%2F10.1.127.197%3A80
Nmap version detection not used! Discovery module may miss some hosts!
[+] 0 URLs remaining
```
