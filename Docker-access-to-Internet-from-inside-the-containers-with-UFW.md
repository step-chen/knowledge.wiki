With this config you can access the internet inside the container.
## Add UFW rules first
Note: confirm what's you IP range of docker bridge network you want access the internet, normally is 172.17.0.0/16.
```text-x-sh
sudo ufw allow from 172.17.0.0/16
sudo ufw default allow incoming
sudo ufw default allow outgoing
sudo ufw default allow routed
sudo ufw disable
sudo ufw enable
```
## Edit docker config
### Edit docker daemon.json
```text-x-sh
sudo vi /etc/docker/daemon.json
```
Then add iptables parameter
```application-json
{
    “iptables”: true
}
```
### Restart docker service
```text-x-sh
sudo systemctl daemon-reload
sudo systemctl restart docker
```