# HTTPS SSL

This project covers DNS subdomain auditing, SSL termination on HAProxy, and HTTP to HTTPS redirection.

## Files

- `0-world_wide_web`: Bash script that audits DNS records for subdomains.
- `1-haproxy_ssl_termination`: HAProxy config enabling SSL termination on port 443.
- `2-redirect_http_to_https`: HAProxy config enforcing HTTPS with 301 redirects.

## Task 0 expected DNS setup

Create these A records in your DNS zone:

- `www` -> `54.165.62.144` (lb-01)
- `lb-01` -> `54.165.62.144`
- `web-01` -> `3.82.209.129`
- `web-02` -> `184.72.182.76`

## Notes for HAProxy tasks

- Build a PEM file from certbot outputs and place it at:
  - `/etc/ssl/private/www.example.com.pem`
- Replace `www.example.com.pem` with your real domain cert bundle.
- Reload HAProxy after config updates:

```bash
sudo service haproxy reload
```
