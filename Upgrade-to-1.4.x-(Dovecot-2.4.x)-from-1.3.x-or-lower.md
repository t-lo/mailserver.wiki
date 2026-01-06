Release 1.4.x includes a breaking change, as upstream Dovecot 2.4 significantly changed its configuration format, which requires manual porting. See https://doc.dovecot.org/2.4.0/installation/upgrade/2.3-to-2.4.html for a list of changes.

To update:

1. Stop the mailserver: `systemctl stop mailserver`
2. Back up your mailserver's state `_server_workspace_`.
3. Update `VERSION` to use mailserver v1.4.0 and / or run `git pull --rebase && git checkout mailserver-v1.4.2` depending on whether you use
   a release tarball or the git repo directly. 
4. CAREFULLY replace your mailserver's `_server_workspace_/etc/dovecot/...` configuration with the release's `dovecot/...`:
   1. If you did not modify any of the files, it's safe to delete
      - `_server_workspace_/etc/dovecot/dovecot.conf`
      - `_server_workspace_/etc/dovecot/conf.d/`

      Make sure to keep `users` / `passwd` though.
      Then copy the release's `dovecot/...` to `_server_workspace_/etc/dovecot/...`.
   2. If you made modifications in files shipped with mailserver, you
      will need to port these to the new syntax.
   3. If you made modifications in default config files shipped with
      Alpine (and included in the mailserver container) you will need to
      port these, too.
5. Start the mailserver: `systemctl start mailserver` (and also any
   optional contrib or monitoring services as required).

## Issues with Dovecot 2.4.x managesieve / pidgeonhole

The managesive-plugin shipped with dovecot 2.4.x has a know issue with sieve's "login" authentication mechanism: https://dovecot.org/mailman3/archives/list/dovecot@dovecot.org/thread/NYRDXBBN6KR647RHCMH545RV3KJ4EG4Z/#NYRDXBBN6KR647RHCMH545RV3KJ4EG4Z .This can be worked around by explicitly using "plain" login. E.g. for
- [sieve-connect](https://github.com/philpennock/sieve-connect/tree/main): use `--authmech plain`
- [Snappymail](https://github.com/the-djmaze/snappymail): disable the "use LITERAL+" authentication option for SIEVE (in the domain config)