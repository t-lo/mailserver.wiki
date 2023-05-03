The core Mailserver container ships pre-configured SMTP(S) and IMAP(S) servers.
It uses HTTP to request and to renew letsencrypt certificates.
These certificates are used by both IMAP(S) and SMTPS(S) servers for TLS connections.
Further, the Mailserver optionally serves as a HTTPS proxy to Grafana dashboards if monitoring is enabled (`METRICS=true` in `settings.env`).

![](https://raw.githubusercontent.com/t-lo/mailserver/main/docs/architecture_mailonly.png)

## Host workspace
- /etc and /var/log

## Services

### SMTP[S]: Postfix

### IMAP[S]: Dovecot

### Fail2Ban for service protection

### HTTP / HTTPS: Caddy
