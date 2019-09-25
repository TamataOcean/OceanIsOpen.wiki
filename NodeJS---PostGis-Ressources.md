[postgresql-nodejs-tutorial](https://linuxhint.com/postgresql-nodejs-tutorial/)

### MAC [install PostGis](https://morphocode.com/how-to-install-postgis-on-mac-os-x/) 
     brew install postgres

### Start the server 
     pg_ctl -D /usr/local/var/postgres start

### Check 
     export PGDATA='/usr/local/var/postgres'
     pg_ctl status

### Create Database 
If that’s a fresh installation, we need to initialize the database cluster: 

     initdb /usr/local/var/postgres
     createdb postgis_oceanSensors

### Enable PostGIS
We’ll use the psql command line utility to connect to the database that we’ve just created: 

     psql postgis_oceanSensors