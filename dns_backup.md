# DNS Backup for yvonnemcguirk.com

This is a backup of the DNS records for `yvonnemcguirk.com` prior to migrating DNS to Cloudflare and email to Google Workspace.

| Name | TTL | Type | Value |
|---|---|---|---|
| yvonnemcguirk.com. | 14400 | A | 192.185.105.210 |
| localhost.yvonnemcguirk.com. | 14400 | A | 127.0.0.1 |
| yvonnemcguirk.com. | 14400 | MX | Priority: 0, Destination: mail.yvonnemcguirk.com |
| mail.yvonnemcguirk.com. | 14400 | A | 192.185.105.210 |
| www.yvonnemcguirk.com. | 14400 | CNAME | yvonnemcguirk.com |
| ftp.yvonnemcguirk.com. | 14400 | CNAME | yvonnemcguirk.com |
| cpanel.yvonnemcguirk.com. | 14400 | CNAME | yvonnemcguirk.com |
| webmail.yvonnemcguirk.com. | 14400 | CNAME | yvonnemcguirk.com |
| yvonnemcguirk.com. | 14400 | TXT | v=spf1 ip4:192.185.81.127 a mx include:websitewelcome.com ~all |
| cpcontacts.yvonnemcguirk.com. | 14400 | A | 192.185.105.210 |
| _carddavs._tcp.yvonnemcguirk.com. | 14400 | SRV | Priority: 0, Weight: 0, Port: 2080, Target: outback.websitewelcome.com |
| _carddavs._tcp.yvonnemcguirk.com. | 14400 | TXT | path=/ |
| _autodiscover._tcp.yvonnemcguirk.com. | 14400 | SRV | Priority: 0, Weight: 0, Port: 443, Target: cpanelemaildiscovery.cpanel.net |
| _caldavs._tcp.yvonnemcguirk.com. | 14400 | SRV | Priority: 0, Weight: 0, Port: 2080, Target: outback.websitewelcome.com |
| _caldavs._tcp.yvonnemcguirk.com. | 14400 | TXT | path=/ |
| cpcalendars.yvonnemcguirk.com. | 14400 | A | 192.185.105.210 |
| whm.yvonnemcguirk.com. | 14400 | A | 192.185.105.210 |
| webdisk.yvonnemcguirk.com. | 14400 | A | 192.185.105.210 |
| autoconfig.yvonnemcguirk.com. | 14400 | A | 192.185.105.210 |
| _caldav._tcp.yvonnemcguirk.com. | 14400 | SRV | Priority: 0, Weight: 0, Port: 2079, Target: outback.websitewelcome.com |
| _caldav._tcp.yvonnemcguirk.com. | 14400 | TXT | path=/ |
| _carddav._tcp.yvonnemcguirk.com. | 14400 | SRV | Priority: 0, Weight: 0, Port: 2079, Target: outback.websitewelcome.com |
| _carddav._tcp.yvonnemcguirk.com. | 14400 | TXT | path=/ |
| autodiscover.yvonnemcguirk.com. | 14400 | A | 192.185.105.210 |
| default._domainkey.yvonnemcguirk.com. | 14400 | TXT | v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAt5lILXVeOXh5WX73tuaspzxk/EBWcWJqW9mLFa09OAnpHPa/BJeidxeL6KIG2LZR+uoNUWpIcPuIzMWol6Fz5n2fTMmxxbAbkw/Szf2srkJOVuExsC8vp6BYqoPf1NmnzpcHb/k/UzfqQpdoNs1hXnBVgkf+Ocx1u38C/OUczrTFILOrJQzzPnqmgq2qMQ2rEPsIBZiL8VCmuZM+cuYyCJHUUdeswBIoRGNzsQInYta9fbL+4fUrVyl11IcSNBqHVstU1ANYPZG8KmyDaHc8JpxJX0P/0HZ5v2GWNrYe7dP6D4UnA3UHzC8fRdVJs8vUC8CAAraSoxee6IEkITAL/wIDAQAB; |
| _dmarc.yvonnemcguirk.com. | 14400 | TXT | v=DMARC1; p=none; rua=mailto:9f57d9f7@mxtoolbox.dmarc-report.com; ruf=mailto:9f57d9f7@forensics.dmarc-report.com; fo=1 |
| _cpanel-dcv-test-record.yvonnemcguirk.com. | 14400 | TXT | _cpanel-dcv-test-record=tmj2tKDSLRcZG8ICd0Cdi9kcxgM089dMohN1lUuZ6KThsHvdcFk9ePl8zeBI3DqT |
| _acme-challenge.yvonnemcguirk.com. | 14400 | TXT | gn6cq3UQke2Gp7RnAagXW7AqwY2JQBilqiTwH7XuMxA |
| _acme-challenge.webdisk.yvonnemcguirk.com. | 14400 | TXT | o_YxLFgyilyHJOZRx11w6Hhk1pzEajJ1vH8-8G0YZyg |
| _acme-challenge.cpcalendars.yvonnemcguirk.com. | 14400 | TXT | G_0gz9O7L7O2SFRvj8YBLr8fmFJ4PtRCko3HEcstJ98 |
| _acme-challenge.cpanel.yvonnemcguirk.com. | 14400 | TXT | 0O9haJfboRgmtkFZwVK-_FSqXiCGlOLDYuwvTNp9ZjM |
| _acme-challenge.webmail.yvonnemcguirk.com. | 14400 | TXT | OYFZoXfiQj6RoLJe-WjG2etlIR_XM6QBIdHcwOceQ5o |
| _acme-challenge.autodiscover.yvonnemcguirk.com. | 14400 | TXT | ZPyk7gOqZqv7RUEfIseqkIeIFkQ9xawxCohSqNHB0Nk |
| _acme-challenge.www.yvonnemcguirk.com. | 14400 | TXT | gjHO7PZLvDBtvQJ6MUSIF6bmpd-t1qNQ18rOlLSWRxg |
| _acme-challenge.cpcontacts.yvonnemcguirk.com. | 14400 | TXT | MEVobghwDKUDOekULBuoYzrShCL8tx-jVzyskB8FEG8 |
| _acme-challenge.mail.yvonnemcguirk.com. | 14400 | TXT | aZwu0S3znotMUf_r4KE53Beh11LNGYU-zXQ8ySGIXOA |
