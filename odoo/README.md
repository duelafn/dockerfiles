
Volume Initialization
=====================

Set up data container:

    docker run --rm -h odoo-data -v /srv/odoo/data:/opt/postgresql --name odoo-data duelafn/postgresql:deb13

    # Create odoo user with ability to create databases and a given password
    docker exec -it odoo-data sudo -u postgres createuser -d -P odoo

    sudo vim data/conf/main/pg_hba.conf
        # Insert "local all odoo scram-sha-256" BEFORE local peer entry
    sudo vim data/conf/main/postgresql.conf
        # unix_socket_directories = '/var/run/postgresql,/opt/postgresql/socket'

    docker exec -it odoo-data /docker/reload

    docker run --rm -h odoo.machinemotion.com -v /srv/odoo:/opt/odoo -p 127.0.0.1:8069:8069 -p 127.0.0.1:8072:8072 --link odoo-data:odoo-data --name odoo cmminc/odoo:deb13


Volume Layout
=============

VOLUME: /opt/odoo


Docker Scripts
==============

    docker run  ... /docker/run
    docker exec ... /docker/stop
