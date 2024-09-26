This is only test on Ubuntu 22.04 and 24.04

## Old trick always, upgrade you system first
```text-x-sh
sudo apt update
sudo apt upgrade
```
## Install desktop environment
### Normal way to install
I prefer three desktop environment, light-wight desktop environment I like xfce4 or Mate Desktop, normal environment just ubuntu-desktop. Choose one desktop environment you want.
*   Ubuntu desktop environment
```text-x-sh
sudo apt install -y gnome-panel gnome-settings-daemon metacity nautilus gnome-terminal ubuntu-desktop
```
*   xfce4 desktop environment
```text-x-sh
sudo apt install xfce4 xfce4-goodies
```
*   Mate desktop environment
```text-x-sh
sudo apt install mate-desktop-environment
```
### More easy way to install
```text-x-sh
sudo apt install tasksel
sudo tasksel
```
## Install VNC server using TightVNC
### Install 
```text-x-sh
sudo apt install tightvncserver
```
### Initialization
First time to start the VNC server.
```text-x-sh
vncserver
```
Follow the cmd to setup the password, after setup the password shutdown the VNC server to continue configuration. Normally the first display should be :1
```text-x-sh
vncserver -kill :1
```
### Modify the xstartup file follow the desktop environment you install before.
```text-x-sh
vi ~/.vnc/xstartup
```
*   Ubuntu desktop environment xstartup to change the content to:
```text-x-sh
#!/bin/sh

[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources

source /etc/profile.d/apps-bin-path.sh
source /etc/profile.d/xdg_dirs_desktop_session.sh

export GNOME_SHELL_SESSION_MODE=ubuntu

XAUTHORITY=$HOME/.Xauthority
export XAUTHORITY

/usr/bin/gnome-session

x-window-manager
```
*   xfce4 desktop environment xstartup to change the content to:
```text-x-sh
#!/bin/sh

unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS

/usr/bin/startxfce4

[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources

export GTK_IM_MODULE=ibus
export QT_IM_MODULE=ibus
export XMODIFIERS=@im=ibus

x-window-manager
```
*   Mate desktop environment xstartup to change the content to:
```text-x-sh
#!/bin/sh

unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS

export GTK_IM_MODULE=ibus
export XMODIFIERS=@im=ibus
export QT_IM_MODULE=ibus

/usr/bin/mate-session

x-window-manager
```
After modify the xstartup to make sure the xstartup file have the execute permission.
```text-x-sh
chmod +x ~/.vnc/xstartup
```
### Startup the VNC server
```text-x-sh
vncserver :1 -localhost no -geometry 1280x800 -depth 32
```
Normally :1 means VNC server will run on display :1, so kill this VNC server should use “`vncserver -kill :1`”, the port should be 5901.
### Make VNC server automate startup
#### Easy config with command
```text-x-sh
sudo vi /etc/tigervnc/vncserver.users
```
Add display config to the file `:<display no>=<user>`, such as:
```text-plain
:1=stephen
```
After finish editing the config, run below command to start the service and enable the service of `tigervncserver@:<display no>.service`.
```text-x-sh
sudo systemctl start tigervncserver@:1.service
sudo systemctl enable tigervncserver@:1.service
```
#### Customize config
Add a service file to the system
```text-x-sh
sudo vi /etc/systemd/system/vncserver_<user>.service
```
Add the content as:
```text-plain
# vncserver service file for Debian or Ubuntu with systemd
#
#  Install vncserver
#  e.g. sudo apt install tightvncserver
#
# 1. Add file /etc/systemd/system/vncserver_<user>.service
#    e.g sudo vi /etc/systemd/system/vncserver_stephen.service
# 2. Edit User=
#    e.g "User=stephen"
# 3. Edit Environment=
#    e.g "Environment="HOME=/home/stephen" "USER=stephen""
# 4. Edit the vncserver parameters in the ExecStart
#    e.g. "ExecStart=/usr/bin/vncserver -geometry 1280x800 -depth 16 -dpi 120 -alwaysshared -localhost :1"
# 5. Run `sudo systemctl daemon-reload`
# 6. Run `sudo systemctl enable vncserver_<user>.service`
#    e.g sudo systemctl enable vncserver_stephen.service

[Unit]
Description=Remote desktop service (VNC)
After=syslog.target network.target

[Service]
Type=forking
User=<user>
Environment="HOME=/home/<user>" "USER=<user>"

# Clean any existing files in /tmp/.X11-unix environment
ExecStartPre=/bin/sh -c '/usr/bin/vncserver -kill :1 > /dev/null 2>&1 || :'
ExecStart=/usr/bin/vncserver :1
ExecStop=/usr/bin/vncserver -kill :1

[Install]
WantedBy=multi-user.target
```
Enable the system service
```text-x-sh
sudo systemctl daemon-reload
sudo systemctl enable vncserver_<user>.service
```