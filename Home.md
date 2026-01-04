Welcome to 'Mailserver' - a no pain, minimal configuration, full-featured mail server.

This project provides a full-featured email server with a strong focus on simplified set-up and ease of operation.

Features included are:
* SMTP[s] and IMAP[s] servers, with managesieve for server-side IMAP filtering
* Fully automated set-up based on very few settings
  * certificates generation is automated, as is renewal (just restart the service)
  * SPF, DKIM, and DMARC integrated by default - helpers are available to guide you through DNS set-up
  * Fail2Ban integrated to auto-ban offending IP addresses based on mail server log entries
  * Basic user handling (add/list/delete, change password, manage aliases)
* Optional monitoring suite with "landing page" summary dashboard as well as detailed dashboards for SMTP server, IMAP server, Fail2Ban, and DNS sanity

## Upgrade notes
* Mailserver 1.4.0 upgrades Dovecot to 2.4. This includes major changes in the dovecot configuration syntax, introduced by upstream in that version. Mailserver dovecot configuration must be migrated during the update. See https://github.com/t-lo/mailserver/wiki/Upgrade-to-1.4.x-(Dovecot-2.4.x)-from-1.3.x-or-lower for a migration guide.
* Mailserver 1.3.0 upgrades [mailman3 contrib](https://github.com/t-lo/mailserver/tree/main/contrib/mailman) to version 0.5, which requires Postgres 16. If you use the mailman contrib you need to upgrade the database manually. See the [mailserver 1.3.0 mailman upgrade docs](Upgrade-mailman-contrib-from-mailserver-1.2.x-or-lower-to-mailserver-1.3.0) for more information.
* Mailserver 1.2.0 introduces breaking changes and needs manual migration when upgrading from 1.1.3 or lower. Check out the [upgrade to 1.2.0 documentation](Upgrade-from-from-Mailserver-1.1.3-or-lower-to-to-Mailserver-1.2.x) for more information.

## Requirements

**For the base mailserver**
* An internet connected server, ideally one you control reverse DNS (PTR record) for.
  PTR is not a requirement but a strong recommendation - if you don't have control over PTR you're more likely to be classified as spammer.
* Control over a domain to serve mails for, as well as a hostname to point to your server's IP 

* About 1GB of RAM (less RAM wasn't tested; please let us know if you use mailserver with less!)
* 10GB of storage (total - for OS, containers, and mailboxes)
* While single core machines will work, 2 cores are recommended.

**For the monitoring suite**
* 2 cores or more
* 2GB - 4GB of RAM
* 15GB of storage (prometheus & pushgateway state)

If you run additional services (like e.g. the [mailman3 contrib](https://github.com/t-lo/mailserver/tree/main/contrib/mailman)) aim for 4GB rather than 2GB of RAM.

## Set up the mail server

To get started, you'll need an internet-connected server as well as a DNS name pointing to it.
DNS is a requirement for getting letsencrypt certificates.

See the [set-up instructions](01-Set-up-your-mail-server) for more.

## Operate the mail server

Operations docs include day-to-day tasks like adjusting "[destination domain trickling](https://github.com/t-lo/mailserver/wiki/02-Operate-the-Mail-Server#manage-trickle-destination-domains)", adding and removing users, managing aliases, changing users' passwords etc.
It also includes backup and restore instructions, and there's a section on importing existing mailboxes.
The documentation also covers renewing letsencrypt certificates.
See the [operations instructions](02-Operate-the-Mail-Server) for details.

## Mail client settings

The server supports plain SMTP (enforces STARTTLS), SMTP over SSL, IMAP, and IMAP over SSL.
- The server name (for both sending and receiving) is `HOSTNAME`.
- SMTP:
  - Port 25 w/ STARTTLS
  - Port 465 w/ SSL/TLS
- IMAP:
  - Port 143 (STARTTLS)
  - Port 993 w/ SSL/TLS

Either "plain" or "login" login is supported. Username is the full `user@domain` name supplied to `user.sh add ...`. Password is the password provided (or generated).

## Mailserver architecture

This discusses internal services, file system layout, and related information.

The Mailserver includes pre-configured services:
- Postfix for handling SMTP[S]
- Dovecot for IMAP[S]
- Caddy for HTTP (letsencrypt) and optionally HTTPS for monitoring / Grafana
- Fail2ban for monitoring Postfix, Dovecot, and (optionally) Grafana logs.
  Fail2ban runs inside the Mailserver container in a separate network namespace and therefore should not affect connections on the Host.

More details are available on the [Mailserver architecture](Mailserver-architecture) page.


## Monitoring suite

The Mailserver ships with an optional, comprehensive monitoring suite to monitor all included services.
The suite uses stock Grafana and Prometheus containers and wires these up to the mailserver container.
A Pushserver is included to allow the mailserver container to publish additional statistics from a script.

The monitoring containers only connect to a private network to access the mailserver metrics.
Caddy, the HTTP server in the mailserver container, proxies HTTPS to Grafana.
The monitoring containers are otherwise not internet accessible, nor can the containers access the internet.

A number of pre-configured dashboards for all services as well as a "home" dashboard with selected metrics from all services are shipped and provisioned to the Grafana container.

More details at the [monitoring page](Mailserver-Monitoring).

## Issues and Workarounds

* [Use custom HTTP / HTTPS ports](Use-custom-ports-for-HTTP---HTTPS) e.g. when the mailserver's host system already runs a web server

## Integrating with other services

The mailserver can easily be extended with other services.
Recipes for often desired services are collected in the [contrib](https://github.com/t-lo/mailserver/tree/main/contrib) folder. 
While these aren't as automated as the core mailserver, the recipes aim to make the set-up of additional services as easy as possible.

Currently, this includes:
* [mailman3](https://github.com/t-lo/mailserver/tree/main/contrib/mailman) via a docker-compose set-up

# Contributing

Check out the [repository layout](Repository-Layout) to get started.
If you'd like to work on a feature please state so in the corresponding [feature issue](https://github.com/t-lo/mailserver/issues?q=is%3Aissue+is%3Aopen+label%3Afeature).
Please create a new issue if none exists for the feature you're aiming to implement.

## Build the container

A `Dockerfile` is provided with this repo. (Re-)Build the container by issuing
```
$ docker build -t myemailserver .
```

Then update `start_mailserver.sh` and replace `ghcr.io/t-lo/mailserver` with `myemailserver` (or any other tag you've used in the `docker build` command above). Start your build:
```
./start_mailserver.sh
```