Contrib mailman 3.0 is upgraded to version 0.5 in mailserver 1.3.0 and now uses Postgres 16.

**THIS REQUIRES A MANUAL DATABASE UPGRADE.**

To upgrade:
1. Create a backup (cp -a) of `_server_workspace_/mailman/database` to someplace safe.
2. Dump the whole mailman postgres database:
   ```
   docker exec -ti  mailman-db /usr/local/bin/pg_dumpall --clean --if-exists -U mailman \
   > db-backup.sql
   ```
3. Stop the mailman service; either
   `systemctl stop mailserver-mailman`
      or
   `docker-compose -f mailman.yaml down`
   (systemd might restart it if you're using a systemd service though)
   1. Now update the `mailman.yaml` docker compose file with the new version.
      This will use mailman3 v0.5, and will add a relaxed `ulimits` setting that works around CPU hogging issues on recent docker versions
      (see https://github.com/maxking/docker-mailman/issues/730#issuecomment-2568159004 for more information).
4. Delete the binary database (you DID create a back-up, in step 1, right??). Re-create the directory.
   ```
   rm -rf _server_workspace_/mailman/database
   mkdir -p _server_workspace_/mailman/database
   ```
5. Remove the postgres mailman user's password.
   Postgres changed password store hashes and importing md5 passwords won't work as expected.
   The password will be set correctly via the `POSTGRES_PASSWORD` variable in mailman.yaml anyway.
   ```
   sed -ri 's/(ALTER ROLE mailman .*) PASSWORD .*/\1;/' db-backup.sql
   ```
6. Start the mailman db ONLY:
   ```
   docker-compose -f mailman.yaml up database
   ```
7. Import the database dump
   ```
   docker exec -ti  mailman-db /usr/local/bin/psql \
       -U mailman -d mailmandb < db-backup.sql
   ```
8. Stop the mailman database
   ```
   docker-compose -f mailman.yaml down
   ```
9. Start the mailman service
   ```
   systemctl start mailserver-mailman
   ```

Verify if everything works via the web interface. You've created 2
back-ups (binary and SQL dump); use these as fall-back.