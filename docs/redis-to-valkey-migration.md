# Redis to Valkey migration

This guide describes how to migrate an existing deployment from Redis to Valkey and how to roll back if necessary.

## Current cache setup

The cache service runs `valkey/valkey:9-alpine` under the Compose service name `nextcloud-valkey` on port `6379`. Existing instances must update the Redis host in their Nextcloud `config.php` from `nextcloud-redis` to `nextcloud-valkey` as part of this migration.

Valkey remains a persistent cache and file-locking backend, as Redis was before the migration:

- RDB snapshots are enabled (Valkey default); AOF remains disabled.
- Each instance uses a fresh `./data/valkey/data` directory for Valkey persistence.
- The existing Redis backup job is retained and backs up Valkey through the `nextcloud-valkey` service.
- Do not reuse the old `./data/redis/data` directory or copy persistence files into Valkey.

Redis Community Edition 7.4 and later (including Redis 8) produce RDB and AOF persistence files that are incompatible with Valkey. Valkey supports the Redis OSS 7.2 persistence format. Keep the old Redis directory untouched for inspection. The new Valkey instance starts with an empty data directory and creates its own RDB snapshots.

## Before you start

**The Compose file is shared by all instances.** The deployment script creates symlinks from each instance to the same central `container.conf/docker-compose.yml`. Changing that file changes the configuration used by every instance the next time it is started or recreated. This is a coordinated migration, not a per-instance rollout. Do not migrate one instance while leaving other instances running with the old Redis service or old configuration.

Plan a maintenance window for all instances.

## Migration

1. Enable Nextcloud maintenance mode in **every** instance. Run this from each instance directory:

   ```sh
   docker-compose exec nextcloud occ maintenance:mode --on
   ```

   Keep maintenance mode enabled until the migration is complete.

2. Stop the application containers in every instance so that in-flight requests and background jobs cannot continue writing. Leave MariaDB and Valkey running:

   ```sh
   docker-compose stop nextcloud nextcloud-nc-backup
   ```

3. Back up the Nextcloud databases and application data for **all** instances. Maintenance mode alone does not stop requests or jobs that were already running; stopping the application containers before the backups avoids writes during the backup.

4. Stop every instance:

   ```sh
   systemctl stop nextcloud-<instance>.service
   ```

   Do not restart any instance while changing the shared Compose file.

5. Update the Redis host in every instance's Nextcloud configuration to the new Compose service name. Run this once on the Docker host; it changes only matching Redis host entries:

   ```sh
   find /srv/docker/nextcloud -path '*/data/nextcloud/config/config.php' -type f -exec sed -i "s/'host' => 'nextcloud-redis'/'host' => 'nextcloud-valkey'/g" {} +
   ```

   Check the result before continuing:

   ```sh
   grep -R "'host' => 'nextcloud-redis'\|'host' => 'nextcloud-valkey'" /srv/docker/nextcloud/*/data/nextcloud/config/config.php
   ```

   Every instance should now point to `nextcloud-valkey`. If your instance root differs, adjust `/srv/docker/nextcloud` accordingly.

6. Deploy the updated shared Compose configuration.

7. Start every instance:

   ```sh
   systemctl start nextcloud-<instance>.service
   ```

   The systemd unit runs Compose `down`, `pull`, and `up -d`, so it recreates the containers and applies the new image and mounts. Do not use `docker-compose start` for this migration; it would only start existing containers without applying the updated configuration.

8. Before disabling maintenance mode, verify in every instance that the Valkey container is healthy and responds to `PING`:

   ```sh
   docker-compose ps nextcloud-valkey
   docker-compose exec nextcloud-valkey valkey-cli ping
   ```

   The PING command must return `PONG`. If Valkey is not healthy or does not respond, keep maintenance mode enabled and investigate.

9. Once Valkey is ready, disable maintenance mode in each instance:

   ```sh
   docker-compose exec nextcloud occ maintenance:mode --off
   ```

   Verify that the RDB snapshot is written to `./data/valkey/data`, the backup job completes for both MariaDB and Valkey, and Nextcloud can access files normally.

## Retrying the migration after a rollback

If a migration attempt was rolled back and you are trying again, Valkey may still have a snapshot from the previous attempt. With Valkey stopped, move its data directory aside before restarting the migration so that Valkey starts with an empty directory:

```sh
mv ./data/valkey/data "./data/valkey/data-previous-$(date +%Y%m%d-%H%M%S)"
mkdir -p ./data/valkey/data
```

This preserves the previous snapshot for inspection. Stale cache or file-lock entries can affect Nextcloud behavior, but do not change the database or user files.

## Operational note

RDB persistence protects the Valkey dataset across ordinary restarts, but it is not a substitute for the Valkey backup. As with Redis, a restart can still lose writes made since the last snapshot. In particular, losing a lock while a request is still writing can allow concurrent operations on the same file.

As with the previous Redis service, Watchtower updates remain enabled for Valkey. This repository does not configure the shared Watchtower instance, so verify its update policy separately. An automatic update can restart Valkey during active requests; if avoiding that risk is required, exclude this container from automatic updates and perform controlled maintenance instead.

For planned manual restarts, stop or drain Nextcloud requests first, then restart Valkey, verify it is healthy, and bring Nextcloud back.

## Rollback to Redis

1. Check each instance. If its Nextcloud container is running, enable maintenance mode:

   ```sh
   docker-compose exec nextcloud occ maintenance:mode --on
   ```

   If the container is already stopped or failed to start, leave it stopped; do not try to use `exec` against it.

2. Back up the current state if needed.

3. Stop every instance:

   ```sh
   systemctl stop nextcloud-<instance>.service
   ```

4. Restore the previous shared Compose definition using `redis:8-alpine`. This change affects all instances because they share the Compose file.

5. Change the Redis host in every instance's `config.php` back to `nextcloud-redis` before starting the instances:

   ```sh
   find /srv/docker/nextcloud -path '*/data/nextcloud/config/config.php' -type f -exec sed -i "s/'host' => 'nextcloud-valkey'/'host' => 'nextcloud-redis'/g" {} +
   ```

6. Do not mount any old `./data/redis/data` directory. Start each Redis service with its own new, empty directory (for example, `./data/redis-rollback/data:/data`). Do not load old Redis snapshots because their format may be incompatible with the current Redis version or contain stale cache or file-lock state.

7. Start every instance:

   ```sh
   systemctl start nextcloud-<instance>.service
   ```

   This recreates the containers with the rollback configuration.

8. Once Nextcloud is running, disable maintenance mode in instances where it was enabled and verify service health.
