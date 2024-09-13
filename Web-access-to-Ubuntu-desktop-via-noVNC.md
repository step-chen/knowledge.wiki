Please follow this [Install VNC server](#root/Jk15YilicglV/LfDCq7wgalV9/mk6sOFOyDnyG/48r372FObyt0) to install the VNC server first.

If you already follow the above step to start a VNC server at port **5901**, and use snap to install noVNC with
```text-x-sh
sudo snap install novnc
```
Startup the noVNC service manually with
```text-x-sh
novnc --listen 8081 --vnc localhost:5901
```
Now you can access to your Ubuntu desktop by `http://<ip-address>:8081`
If you want to startup the noVNC service automate just follow this command
```text-x-sh
sudo snap set novnc services.n8081.listen=8081 services.n8081.vnc=localhost:5901
```

[Install noVNC from Snap Package](https://github.com/novnc/noVNC?tab=readme-ov-file#installation-from-snap-package)