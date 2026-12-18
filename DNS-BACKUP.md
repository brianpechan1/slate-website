# Namecheap DNS for slategrowthpartners.com: backup before go-live

Saved 2026-12-17 from Namecheap → Domain List → slategrowthpartners.com → Advanced DNS, right before the switch.
Nameservers: Namecheap BasicDNS (dns1/dns2.registrar-servers.com). DNSSEC: off. No URL-redirect, AAAA or CAA records.

## Host records (all TTL Automatic)

| Type | Host | Value |
|---|---|---|
| A | @ | 162.159.140.166 |
| CNAME | cal | sites.ludicrous.cloud. |
| CNAME | terms | brianpechan1.github.io. |
| CNAME | www | sites.ludicrous.cloud. |
| TXT | @ | google-site-verification=Cj4OTYqIwrBZEIgmLgOvDHzF7SAEqxIvWEUthUODFgc |
| TXT | @ | v=spf1 include:_spf.google.com ~all |
| TXT | _dmarc | v=DMARC1; p=none; rua=mailto:brian@slategrowthpartners.com |
| TXT | google._domainkey | v=DKIM1;k=rsa;p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAx7Iwi81qUFNaOpDwIfWwEVVScpiVGz4rClX9f5PXk09rsHulCIDNdMt7LyHjXZznAns3/I5/cO1cwc8251CZbvO8HvPLXnZx8to9BnKONwR3zaQxK/kswalmTdtDZyfl74NAaueWvzdys+vY6nrdG3hjP8V4EMZvRjIXi/q6qh30wcpKOw3TIl995xaUgTJE+p4t9/VyRCbEZYfN0FI1LhwKSpxrvkZ8WwDJ3zUS7nWGJQPZpnFhDEQwubseTZ2qNC/IQXeQSns+8QmNLQ7sN8ldUUNo0YzaSk6SEpPuFcpbgPGG67In+A9UgK/rQ3CxAar2/BgQeS2y8xY19AIFAQIDAQAB |

## Mail settings: Custom MX

| Type | Host | Value | Priority |
|---|---|---|---|
| MX | @ | SMTP.GOOGLE.COM. | 1 |

## Changes made at go-live (only these two)

| Type | Host | Before | After |
|---|---|---|---|
| A | @ | 162.159.140.166 | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| CNAME | www | sites.ludicrous.cloud. | brianpechan1.github.io. |

**To roll back:** delete the four GitHub A records and re-add `A @ 162.159.140.166`; set `www` back to `sites.ludicrous.cloud.`. The old site is still live in GoHighLevel.
