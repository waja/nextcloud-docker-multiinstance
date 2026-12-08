## Example deployment

```sh
apt install git &&\
git clone https://github.com/waja/nextcloud-docker-multiinstance.git /usr/local/src/nextcloud-docker-multiinstance &&\
mkdir -p /srv/docker/nextcloud && cd /srv/docker/nextcloud &&\
ln -s /usr/local/src/nextcloud-docker-multiinstance/ container.conf &&\
ln -s container.conf/deploy_nextcloud.sh . &&\
./deploy_nextcloud.sh 
```

### Initial configuration

In your instance directory

```sh
./container.conf/update.sh  --bootstrap
```

### Cache backend

The current deployment uses Valkey with RDB persistence as a cache and file-locking backend, and retains the Valkey backup job. The Compose service is named `nextcloud-valkey` and listens on port `6379`. The Nextcloud configuration still uses the Redis-compatible `redis` and `memcache.*` settings, but its `redis.host` must point to `nextcloud-valkey`. The `update.sh --bootstrap` command configures this host for new instances.

For details on migrating an existing Redis deployment, including coordinated migration, backups, rollback and operational precautions, see [Redis to Valkey migration](docs/redis-to-valkey-migration.md).
