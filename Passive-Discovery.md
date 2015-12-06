# RECON-NG
## URL
 https://bitbucket.org/LaNMaSteR53/recon-ng
## API key
 http://ipinfodb.com/register.
```
[recon-ng][default] > workspaces add SUCK
[recon-ng][SUCK] > add domains suck.testlab
[recon-ng][SUCK] > add companies
company (TEXT): SUCK company
description (TEXT): Recon!
[recon-ng][SUCK] > use recon/domains-hosts/bing_domain_web
[recon-ng][SUCK][bing_domain_web] > run

------------
SUCK.TESTLAB
------------
[*] URL: https://www.bing.com/search?first=0&q=domain%3Asuck.testlab
[recon-ng][SUCK][bing_domain_web] > use recon/domains-hosts/google_site_web
[recon-ng][SUCK][google_site_web] > run

------------
SUCK.TESTLAB
------------
[*] URL: https://www.google.com/search?start=0&filter=0&q=site%3Asuck.testlab
[*] You've been temporarily banned by Google for violating the terms of service.
[recon-ng][SUCK][google_site_web] > run

------------
SUCK.TESTLAB
------------
[*] URL: https://www.google.com/search?start=0&filter=0&q=site%3Asuck.testlab
[*] You've been temporarily banned by Google for violating the terms of service.
[recon-ng][SUCK][google_site_web] > use recon/domains-hosts/baidu_site
[recon-ng][SUCK][baidu_site] > run

------------
SUCK.TESTLAB
------------
[*] URL: http://www.baidu.com/s?pn=0&wd=site%3Asuck.testlab
[recon-ng][SUCK][baidu_site] > use recon/domains-hosts/brute_hosts
[recon-ng][SUCK][brute_hosts] > run

[recon-ng][SUCK][brute_hosts] > use recon/domains-hosts/netcraft
[recon-ng][SUCK][netcraft] > run

[recon-ng][SUCK][netcraft] > use recon/hosts-hosts/resolve
[recon-ng][SUCK][resolve] > run

[recon-ng][SUCK][resolve] > use recon/hosts-hosts/reverse_resolve
[recon-ng][SUCK][reverse_resolve] > run

[recon-ng][SUCK][reverse_resolve] > use discovery/info_disclosure/interesting_files
[recon-ng][SUCK][interesting_files] > run

keys add ipinfodb_api [KEY]
[recon-ng][TM][interesting_files] > use recon/hosts-hosts/ipinfodb
[recon-ng][TM][ipinfodb] > run

[recon-ng][SUCK][interesting_files] > use recon/domains-contacts/whois_pocs
[recon-ng][SUCK][whois_pocs] > run

[recon-ng][SUCK][whois_pocs] > use recon/domains-contacts/pgp_search
[recon-ng][SUCK][pgp_search] > run

recon-ng][SUCK][pgp_search] > use recon/contacts-credentials/hibp_paste
[recon-ng][SUCK][hibp_paste] > run

[recon-ng][SUCK] > use reporting/html
[recon-ng][SUCK][html] > set CREATOR HP2
CREATOR => HP2
[recon-ng][SUCK][html] > set CUSTOMER HP2
CUSTOMER => HP2
[recon-ng][SUCK][html] > run
[*] Report generated at '/root/.recon-ng/workspaces/default/results.html'.

```

# Discover Scripts
## Installation (in Kali Linux)
```
git clone https://github.com/leebaird/discover.git /opt/discover
cd /opt/discover 
./update.sh
```

# Spiderfoot
## Installation
```
mkdir /opt/spiderfoot/
download http://sourceforge.net/projects/spiderfoot/?source=typ_redirect
pip install lxml netaddr M2Crypto cherrypy mako
```

Creating password lists
# wordhound
## Installation
```
https://bitbucket.org/mattinfosec/wordhound.git
```