Setup WireGuard server use wg-easy docker compose
-------------------------------------------------

### Things must know

#### PASSWORD\_HASH

`PASSWORD_HASH=$$2a$$12$$31H.ZEl74tEF98shuIWWxe2PTsljr3vEMRfU7HL8dPvNJTImcUgRq`

This is the password hash of password 123456, see [How\_to\_generate\_an\_bcrypt\_hash.md](https://github.com/wg-easy/wg-easy/blob/master/How_to_generate_an_bcrypt_hash.md) to know how to get this hash value, 123456 will be the password when you login to the wg-easy config webui. But now the way on the howto have a little issue, so use this command to instead:

```text-x-sh
sudo docker run -it ghcr.io/wg-easy/wg-easy /app/wgpw.sh 123456
```

If the output of the above command is:

`PASSWORD_HASH='$2a$12$31H.ZEl74tEF98shuIWWxe2PTsljr3vEMRfU7HL8dPvNJTImcUgRq'`

Because we are using docker compose yaml, replace each $ symbol with two $$ symbols. So the PASSWORD\_HASH in the yaml will be:

`PASSWORD_HASH=$$2a$$12$$31H.ZEl74tEF98shuIWWxe2PTsljr3vEMRfU7HL8dPvNJTImcUgRq`

Remember to use a password to replace the simple password 123456.  

#### Comment about the IP and IP range we used for the server:

*   `192.168.0.1` the host network gateway, please change to your host network gateway.
*   `192.168.0.0/24` the host network IP range, please also change to your host network IP range.
*   `10.8.0.x` your virtual network IP range, don't need to change unless you prefer another IP range.
*   `10.8.0.0/24` your virtual network IP range set by `10.8.0.x`

### Docker compose file

```text-x-yaml
services:
  wg-easy:
    container_name: wg-easy
    image: ghcr.io/wg-easy/wg-easy
    network_mode: bridge
    environment:
      - LANG=chs # or en, de ...
      - WG_HOST=stepchen.tpddns.cn
      - WG_DEFAULT_DNS=192.168.0.1,114.114.114.114,8.8.8.8,8.8.4.4
      - PORT=7000
      - WG_DEFAULT_ADDRESS=10.8.0.x
      - WG_PORT=7001
      - WG_PRE_UP = iptables -t nat -F; iptables -F;  # Flush all rules
      - WG_POST_UP=iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
      - WG_POST_DOWN=iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
      - WG_ALLOWED_IPS=114.114.114.114,8.8.8.8,8.8.4.4,192.168.0.0/24,10.8.0.0/24
      - PASSWORD_HASH=$$2a$$12$$31H.ZEl74tEF98shuIWWxe2PTsljr3vEMRfU7HL8dPvNJTImcUgRq
      - UI_TRAFFIC_STATS=true
      - UI_CHART_TYPE=3 # (0 Charts disabled, 1 # Line chart, 2 # Area chart, 3 # Bar chart)
      # - WG_ENABLE_ONE_TIME_LINKS=true
      - UI_ENABLE_SORT_CLIENTS=true
      # - WG_ENABLE_EXPIRES_TIME=true
    volumes:
      - /mnt/appdata/wgeasy:/etc/wireguard
    ports:
      - 7000:7000/tcp
      - 7001:7001/udp
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1
      - net.ipv4.ip_forward=1
    restart: unless-stopped
```

After start the docker container you can use http://<you\_public\_ip>:7000 to access the server webui with password you set with PASSWORD\_HASH.

Setup WireGuard client
----------------------

### Install WireGuard client

```text-x-sh
sudo apt update
sudo apt install wireguard
```

### Create client and get config file from server

Access to the server webui and create a new client, then download the client config file to the client. Then move the config file to the `/etc/wireguard/` directory. Such as your downloaded config file from server is `stepchen-pc.conf` at `/home/stepchen/Downloads/`: 

```text-x-sh
sudo mv /home/stepchen/Downloads/stepchen-pc.conf /etc/wireguard/wg0.conf
```

Notes: the file name `wg0.conf` means `wg0` will be the name to start WireGuard connection.

### Commands of WireGuard

```text-x-sh
# Start the connection
sudo wg-quick up wg0
# Stop the connection
sudo wg-quick down wg0
# Show current connection
sudo wg show
```

### Add the connection as service

```text-x-sh
# Create the system service and start it immediately
sudo systemctl enable --now wg-quick@wg0
# Remove the system service and stop it immediately
sudo systemctl disable --now wg-quick@wg0
```