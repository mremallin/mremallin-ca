Title: Moving to ECDSA 384-bit Certificates with Let's Encrypt
Category: Information
Tags: ecdsa
Authors: Mike Mallin
Summary: Following the new certificate guidance
Date: 2026-12-07

I use [Let's Encrypt](https://letsencrypt.org/) to issue certificates for my website. With all the news coming out about moving to more secure certificates, I found the following command to update certbot to use 384-bit keys for ECDSA instead of the previous 256-bit keys.

```bash
root@mremallin:~# certbot certificates
Saving debug log to /var/log/letsencrypt/letsencrypt.log

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Found the following certs:
  Certificate Name: mremallin.ca-0001
    Serial Number: <redacted>
    Key Type: ECDSA
    Domains: mremallin.ca
    Expiry Date: 2027-01-15 17:21:14+00:00 (VALID: 39 days)
    Certificate Path: <redacted>
    Private Key Path: <redacted>
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```

```bash
~# certbot reconfigure --cert-name <certificate name> --elliptic-curve=secp384r1
```

The new certificate type will take effect at the next renewal. There is a performance impact by moving to 384-bit keys (about 1/3 the speed of 256-bit keys), as they have not yet been optimized in OpenSSL yet.

# References
- https://community.letsencrypt.org/t/ecdsa-384-issuance/203886
