QA
----

#### Error after image update

```text-x-sh
sudo docker exec -it --user www-data nextcloud php occ upgrade
```

#### File operations

```text-x-sh
# Rescan the AppData folder
sudo docker exec -it --user www-data nextcloud /var/www/html/occ files:scan-app-data
# Rescan all files
sudo docker exec -it --user www-data nextcloud /var/www/html/occ files:scan --all
# Cleanup filecache
sudo docker exec -it --user www-data nextcloud /var/www/html/occ files:cleanup
# Try and repair malformed filesystem tree structures
sudo docker exec -it --user www-data nextcloud /var/www/html/occ files:repair-tree
```
#### Open or turn off maintenance mode
```text-x-sh
sudo docker exec -it --user www-data nextcloud /var/www/html/occ maintenance:repair
sudo docker exec -it --user www-data nextcloud /var/www/html/occ maintenance:mode --on
sudo docker exec -it --user www-data nextcloud /var/www/html/occ maintenance:mode --off
```
#### Enter sh of Nextcloud container

```text-x-sh
sudo docker exec -it -u www-data nextcloud sh
```

Docker Compose file 
--------------------

```text-x-yaml
services:
	nextcloud_db:
		image: mariadb
 		container_name: nextcloud_db
		network_mode: host
		command: --transaction-isolation=READ-COMMITTED --binlog-format=ROW # --innodb-read-only-compressed=OFF
		environment:
			- TZ=Asia/ShangHai
			- MYSQL_ROOT_PASSWORD=<passwd>
			- MYSQL_PASSWORD=<passwd>
			- MYSQL_DATABASE=nextcloud
			- MYSQL_USER=nextcloud
		volumes:
			- /mnt/appdata/nextcloud/db:/var/lib/mysql
		restart: unless-stopped

	nextcloud:
		container_name: nextcloud
		image: nextcloud
		network_mode: host
		environment:
			- TZ=Asia/ShangHai
			- MYSQL_PASSWORD=<passwd>
			- MYSQL_DATABASE=nextcloud
			- MYSQL_USER=nextcloud
			- MYSQL_HOST=127.0.0.1:3306
			- PHP_MEMORY_LIMIT=8G
			- PHP_UPLOAD_LIMIT=8G
		depends_on:
			- nextcloud_db
		volumes:
			- /mnt/appdata/nextcloud/html:/var/www/html
			- /mnt/storage/nextcloud_data:/var/www/html/data
			- /mnt/appdata/nextcloud/etc/apache2/ports.conf:/etc/apache2/ports.conf
			- /mnt/appdata/nextcloud/etc/apache2/sites-enabled:/etc/apache2/sites-enabled
			- /mnt/appdata/nextcloud/etc/apache2/sites-available:/etc/apache2/sites-available
		restart: unless-stopped
```

Notes: Don't mount below directories at first startup, then copy it out from container to host, so that you can make some custom config for Nextcloud apache2 server inside container, such as custom ports to use inside container.  
\- /mnt/appdata/nextcloud/etc/apache2/ports.conf:/etc/apache2/ports.conf  
\- /mnt/appdata/nextcloud/etc/apache2/sites-enabled:/etc/apache2/sites-enabled  
\- /mnt/appdata/nextcloud/etc/apache2/sites-available:/etc/apache2/sites-available

```text-x-sh
	sudo docker cp container:src_path host_dest_path
```

Change Nextcloud port inside Container
--------------------------------------

Change the Listen port for /mnt/appdata/nextcloud/etc/apache2/ports.conf:/etc/apache2/ports.conf to the ports you want. Such as:

```text-plain
Listen 9088
<IfModule ssl_module>
       Listen 20443
</IfModule>

<IfModule mod_gnutls.c>
       Listen 20443
</IfModule>
```

Change VirtualHost port for 000-default.conf  default-ssl.conf to the ports you want inside /mnt/appdata/nextcloud/etc/apache2/sites-available:/etc/apache2/sites-available and /mnt/appdata/nextcloud/etc/apache2/sites-enabled:/etc/apache2/sites-enabled