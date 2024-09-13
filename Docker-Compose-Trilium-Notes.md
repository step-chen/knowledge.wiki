A  large personal knowledge bases.
## Docker Compose file docker-compose.yml
```text-x-yaml
services:
	trilium:
		image: zadam/trilium:latest
		container_name: trilium
		network_mode: bridge
		restart: always
		environment:
			- TRILIUM_DATA_DIR=/home/node/trilium-data
		ports:
			- "8085:8080"
		volumes:
			- /mnt/appdata/trilium:/home/node/trilium-data
		deploy:
			resources:
				limits:
					cpus: '2'
					memory: 4096M
```