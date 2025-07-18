# Ubuntu LXC Container with Desktop Setup and Configuration

This guide outlines the steps to create and configure an LXC container named `sut` with specific network, security, and device settings, followed by post-installation configuration within the container for a desktop environment, VNC server, and USB Wi-Fi passthrough.

---

## 1. LXC Container Creation and Initial Configuration

These steps are performed on the LXC host.

1.  **Launch the Container:**
    Create a new LXC container named `sut` using the `ubuntu:plucky` image and store it in the `lxdpool`.

    ```bash
    lxc launch ubuntu:plucky sut -s lxdpool
    ```

2.  **Set Static IP Address (Optional - Overwritten Later):**
    Assign a temporary static IPv4 address to `eth0` for `sut`. Note that this specific setting will be overwritten in the `lxc config edit` step.

    ```bash
    lxc config device set sut eth0 ipv4.address 10.165.51.100
    ```

3.  **Enable Privileged Mode (Optional - Overwritten Later):**
    Set the container to run in privileged mode. This specific setting will also be overwritten in the `lxc config edit` step.

    ```bash
    lxc config set sut security.privileged true
    ```

4.  **Edit Container Configuration:**
    Open the container's configuration for detailed editing. This will launch a text editor (e.g., `vi` or `nano`) where you'll paste the provided configuration.

    ```bash
    lxc config edit sut
    ```

    Paste the following configuration into the editor. This configuration sets image metadata, enables privileged mode, and configures various devices including shared directories, a GPU, USB passthrough, and a physical NIC.

    ```yaml
    config:
      image.architecture: amd64
      image.description: ubuntu 25.04 amd64 (release) (20250701)
      image.label: release
      image.os: ubuntu
      image.release: plucky
      image.serial: "20250701"
      image.type: squashfs
      image.version: "25.04"
      nvidia.driver.capabilities: all
      raw.lxc: |
        lxc.cap.drop =
        lxc.apparmor.allow_nesting = 1
        lxc.apparmor.profile = unconfined
      security.privileged: "true"
    devices:
      downloads:
        path: /home/stephen/Downloads
        source: /home/stephen/Downloads
        type: disk
      eth0:
        ipv4.address: 10.165.51.100
        name: eth0
        network: lxdbr0
        type: nic
      gpu:
        type: gpu
      rfkill:
        path: /dev/rfkill
        type: unix-char
      root:
        path: /
        pool: lxdpool
        type: disk
      usb:
        type: usb
      wlxd4840956c786:
        name: wlan0
        nictype: physical
        parent: wlxd4840956c786
        type: nic
      workspace:
        path: /home/stephen/workspace
        source: /home/stephen/workspace
        type: disk
    ```

    **Note:** The `gpu`, `realtek-usb`, and additional `raw.lxc` settings mentioned later in the source material should be added during this `lxc config edit` step as well. Ensure these entries are correctly nested under `devices` and `config` respectively. For the `gpu` and `realtek-usb` in `devices`, add:

    ```yaml
      gpu:
        gputype: physical
        type: gpu
      realtek-usb:
        productid: c811
        type: usb
        vendorid: 0bda
    ```

---

## 2. Inside the LXC Container (Post-Launch Configuration)

After the container is running, execute these commands inside the `sut` container. You can access the container's shell using `lxc exec sut -- /bin/bash`.

1.  **Install Basic Utilities and Desktop Environment:**

    ```bash
    apt update
    apt install -y net-tools ssh ubuntu-desktop dbus-x11 gnome-session
    ```

2.  **Configure SSH for Password Authentication:**
    Open the SSH daemon configuration file and ensure password authentication is enabled.

    ```bash
    sudo vi /etc/ssh/sshd_config
    ```

    Add or uncomment the line:

    ```
    PasswordAuthentication yes
    ```

3.  **User Management:**
    Delete the default `ubuntu` user and create a new user named `stephen` with sudo privileges.

    ```bash
    sudo deluser --remove-home ubuntu
    sudo adduser stephen
    sudo usermod -aG sudo stephen
    ```

4.  **TigerVNC Server Setup:**
    Install TigerVNC and set up a VNC password for the `stephen` user.

    ```bash
    sudo apt install -y tigervnc-standalone-server
    su - stephen -c "vncpasswd"
    ```

5.  **Configure TigerVNC:**
    Edit the TigerVNC configuration file for `stephen`.

    ```bash
    sudo vi /home/stephen/.config/tigervnc/config
    ```

    Add or modify the following lines:

    ```
    # SecurityTypes = VncAuth
    session=ubuntu
    rfbport = 5905
    geometry=1920x1080
    depth=24
    localhost=no
    # alwaysshared
    ```

6.  **Polkit Rule for Admin Privileges:**
    Create a Polkit rule to allow users in the `sudo` group (like `stephen`) to perform administrative actions without repeated authentication prompts. **Be aware this is a security risk.**

    ```bash
    sudo vi /etc/polkit-1/rules.d/00-allow-all-for-stephen.rules
    ```

    Paste the following content:

    ```javascript
    /*
     * Grant administrator-like privileges to 'vncuser' for all actions
     * that require admin authentication.
     *
     * WARNING: This is a significant security risk and effectively gives
     * the user full control over the system via the Polkit framework.
     */
    polkit.addRule(function(action, subject) {
        if (subject.isInGroup("sudo")) {
            // This rule applies to any action that requires administrator authentication.
            // The check 'polkit.Result.AUTH_ADMIN' ensures we only override actions
            // that would normally require a root/sudo password.
            if (action.lookup("polkit.implicit_authorization") == polkit.Result.AUTH_ADMIN) {
                // 'AUTH_SELF_KEEP' allows the user to authenticate with their own password
                // and keeps them authorized for a short period.
                return polkit.Result.AUTH_SELF_KEEP;
            }
        }
    });
    ```

7.  **Wireless and Time Configuration:**
    Install `iwd` for improved wireless management and set the timezone.

    ```bash
    sudo apt install -y iwd
    sudo timedatectl set-timezone Asia/Shanghai
    ```

8.  **USB Wi-Fi Device Udev Rules:**
    Create a udev rule to set permissions for a specific Realtek USB Wi-Fi device. This assumes the device has Vendor ID `0bda` and Product ID `c811`.

    ```bash
    sudo tee /etc/udev/rules.d/99-usb-wifi.rules <<EOF
    SUBSYSTEM=="usb", ACTION=="add", ATTR{idVendor}=="0bda", ATTR{idProduct}=="c811", GROUP="pludev", MODE="0666"
    EOF
    ```

    Reload udev rules and trigger device re-recognition:

    ```bash
    sudo udevadm control --reload
    sudo udevadm trigger
    ```

9.  **NetworkManager Configuration:**
    Ensure NetworkManager manages all devices.

    ```bash
    sudo vi /etc/NetworkManager/NetworkManager.conf
    ```

    Under the `[keyfile]` section, add or modify:

    ```
    [keyfile]
    unmanaged-devices=none
    ```

10. **Disable ModemManager:**
    Stop and disable ModemManager service to prevent conflicts, especially with Wi-Fi devices.

    ```bash
    sudo systemctl stop ModemManager.service
    sudo systemctl disable ModemManager.service
    ```

11. **TigerVNC Systemd Service:**
    Create a systemd service file to automatically start TigerVNC on boot.

    ```bash
    sudo vi /etc/systemd/system/vncserver@.service
    ```

    Paste the following content:

    ```
    [Unit]
    Description=Start TigerVNC at startup
    After=syslog.target network.target

    [Service]
    Type=forking
    User=stephen
    WorkingDirectory=/home/stephen
    PIDFile=/home/stephen/.config/tigervnc/%H:%i.pid
    ExecStart=/usr/bin/vncserver :%i
    ExecStop=/usr/bin/vncserver -kill :%i

    [Install]
    WantedBy=multi-user.target
    ```

    Reload systemd daemon and enable the VNC service for display `5` (port `5905`):

    ```bash
    sudo systemctl daemon-reload
    sudo systemctl enable vncserver@5.service
    ```

12. **Disable Wayland for GDM3:**
    Edit the GDM3 configuration to disable Wayland, which can sometimes cause issues with VNC.

    ```bash
    sudo vi /etc/gdm3/custom.conf
    ```

    Uncomment or add the line:

    ```
    WaylandEnable=false
    ```

---

You should now have a fully configured LXC container with a desktop environment and VNC access. Remember to replace `stephen` with your desired username and adjust paths as necessary for your specific setup.