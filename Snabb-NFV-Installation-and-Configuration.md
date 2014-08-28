(See [[Snabb NFV Architecture]] for background.)

## Network node

Install and enable the Snabb NFV mechanism driver for Neutron.

## Database node

Install the [`snabb-sync-master`](https://github.com/SnabbCo/snabbswitch/blob/master/src/designs/neutron/neutron-sync-master) script. The script reads it configuration from the following environment variables:

* `DB_USER` MySQL database username for accessing Neutron tables.
* `DB_PASSWORD` MySQL database password.
* `DB_DUMP_PATH` Path where the database sync snapshot should be created.
* `DB_HOST` (default: `localhost`) MySQL database hostname.
* `DB_PORT` (default: `3306`) MySQL database port number.
* `DB_NEUTRON` (default: `neutron_ml2`) MySQL database name containing Neutron configuration.
* `DB_NEUTRON_TABLES` (default: all relevant) MySQL tables to synchronized (space-separated list).
* `SYNC_LISTEN_HOST` (default: localhost) Host/address for this sync master daemon to listen on.
* `SYNC_LISTEN_PORT` (default: 9418) Port number for this sync master daemon to listen on.

## Compute node

