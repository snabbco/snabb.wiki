(See [[Snabb NFV Architecture]] for background.)

## Network node

Install and enable the Snabb NFV mechanism driver for Neutron.

## Database node

Install the [`snabb-sync-master`](https://github.com/SnabbCo/snabbswitch/blob/master/src/designs/neutron/neutron-sync-master) script. The script reads it configuration from the following environment variables:

| Variable            | Default | Meaning |
| ------------------- | ------- | ------- |
| `DB_USER`           || MySQL database username for accessing Neutron tables|
| `DB_PASSWORD`       || MySQL database password.
| `DB_DUMP_PATH`      || Path where the database sync snapshot should be created.
| `DB_HOST`           |`localhost`| MySQL database hostname.
| `DB_PORT`           |`3306`| MySQL database port number.
| `DB_NEUTRON`        |`neutron_ml2`| MySQL database name containing Neutron configuration.
| `DB_NEUTRON_TABLES` |(all relevant)|MySQL tables to synchronized (space-separated list).
| `SYNC_LISTEN_HOST`  |`localhost`| Host/address for this sync master daemon to listen on.
| `SYNC_LISTEN_PORT`  |`9418`|Port number for this sync master daemon to listen on.

## Compute node

