# Using Anthias Digital Signage on Raspberry Pi 5

Anthias is a free open source system for turning any TV into a digital sign (aka. Kiosk or info screen) <br />
See https://anthias.screenly.io/

GitHub repository: https://github.com/Screenly/Anthias/

Anthias only supports Debian-based Armbian images (Bookworm / Trixie). The installer wires up the Docker apt repository under download.docker.com/linux/debian, so Ubuntu-based Armbian downloads (Jammy / Noble) will fail at the apt update step.

## Installing an OS on Raspberry Pi

Use Raspberry Pi Imager to install Raspberry Pi OS Lite 64-bit on an SD card (32 GB).

During the installation process you will be asked to 
- enter a root username and password.
- enter Wifi name and password
- whether to enable SSH - choose yes
- whether to enable Raspberry Pi Connect - choose yes

Boot up on the new OS and install Anthias by using its installation script.

    bash <(curl -sL https://install-anthias.srly.io)

When Anthias starts up you will see its logo screen. \
You can break out to a console by pressing Ctrl + Alt + F1 (or Alt + F4)

With this installation method you have SSH access to the Raspberry Pi for further customization. 
If you choose to install Anthias directly from the Raspberry Pi Imager you will get BalenaOS and no SSH access.

## Configuring wifi
In the console you can configure wifi with this command on Raspian OS

    sudo raspi-config

or using `nmcli` (Network Manager Command Line Interface) on Raspberry Pi Lite.

Newer Ubuntu server versions use Netplan to manage network interfaces via YAML files.

Command to see available wifi networks

    nmcli dev wifi list

Command to connect to a wifi network

    sudo nmcli --ask dev wifi connect <example_ssid>

See more here https://www.raspberrypi.com/documentation/computers/configuration.html#wireless-connection

Sometimes connection fails because the Wifi access point does not allow more connections.
Try connecting to 5G instead.

If you know the name (SSID) of the wifi you do not have to be in the presence of the wifi to preconfigure
Raspberry Pi to connect to it. Just issue these commands, if the SSID is for example "ALK-Internet"

```
sudo nmcli connection add type wifi ifname wlan0 con-name "ALK-Internet" ssid "AK-net" \
  connection.autoconnect yes \
  connection.autoconnect-priority 100
```
If a password is required the command is

```
sudo nmcli connection add \
  type wifi \
  ifname wlan0 \
  con-name "ALK-Internet" \
  ssid "AK-net" \
  wifi-sec.key-mgmt wpa-psk \
  wifi-sec.psk "YOUR_PASSWORD" \
  connection.autoconnect yes \
  connection.autoconnect-priority 100
```

### Verifying Wifi Connection
Use `ifconfig wlan0` to check for an IP address or `iwconfig` to see the connected SSID. 

## Accessing the Anthias Management UI

Open a web browser on a PC that is connected to the same LAN or wifi and enter http://<ip address>
where *IP address* is the IP address of the Raspberry Pi.

When Anthias boots up it also shows a splash screen with its IP address for a few seconds.

## Remote Access to Anthias Management UI

The Management UI is provided by an Anthias web server listening on port 80 on the Raspberry Pi.

You can gain access to the Raspberry Pi from a remote PC by using the free [Raspberry Pi Connect](https://www.raspberrypi.com/software/connect/) service.

Or you can use [Tailscale](https://tailscale.com/) which is free for personal use.

With Tailscale and Raspberry Pi Connect you don't need to configure NAT or port forwarding on the router. 
You access the Raspberry Pi via Tailscale's or Raspberry Pi Connect's cloud service.

When you make the Raspberry Pi Image using the Raspberry Pi Imager program on Windows you are asked if you
want to install Raspberry Pi Connect - say yes.

Create a account in Raspberry Pi Connect (sign in with Google using your Google account).

Install Tailscale on the Raspberry Pi. See https://tailscale.com/download/linux

Create an account in Tailscale (sign in with Google using your Google account).

Login to the Tailscale Admin Console

Add your Raspberry Pi as a machine in Tailscale.

Give it a tag `webserver`.

Define a service. Call it e.g. "anthias-raspberry4" and connect it to port tcp:443

Define the same service on the Raspberry device with a command like this

    sudo tailscale serve --service=svc:anthias-raspberry4 --https=443 127.0.0.1:80

Approve the service in the Tailscale admin console.

No Exit Node is needed, but a Funnel is needed.

### Create a funnel to the Anthias web server

See https://tailscale.com/docs/reference/examples/funnel

    sudo tailscale funnel --bg 80

To see funnel status: `tailscale funnel status`

```
# tailscale funnel status

# Funnel on:
#     - https://raspberrypi-4-anthias.tailccc4a6.ts.net

https://raspberrypi-4-anthias.tailccc4a6.ts.net (Funnel on)
|-- / proxy http://127.0.0.1:80
```

You can now acceess the Anthias web server via a URL like this

https://raspberrypi.tailccc4a6.ts.net/

## How to Update Anthias

When the Anthias **System Info** page shows "Update avaliable" you update by

- SSH into your device (using Raspberry Pi Connect)
- Run the upgrade script:~/anthias/bin/run_upgrade.sh

# Web Camera

An AXIS M1025 web camera is available at the local LAN at IP address 10.52.252.10.
It has a local web server running port 80 from which you can see a live video feed from the camera.

## Remote access to the web camera via a Tailscale funnel

    sudo tailscale funnel --bg http://10.52.252.10

## Remote Access to both the Web Camera and Anthias

An nginx reverse proxy is used to give remote access to both the local Anthias web server at port 80 
and a web camera with an embedded web server at port 80 and LAN IP address 10.52.252.10

Assuming 
- The Anthias web server is on 127.0.0.1:80
- The camera's embedded web server is on 10.52.252.10:80
- Nginx listens on 127.0.0.1:8081
- One Tailscale Funnel forwards to http://127.0.0.1:80.  (Anthias)
- One Tailscale Funnel forwards to http://127.0.0.1:8081 (the webcam)

nginx.conf file forwarding traffic on port 8081 to the webcam

```
server {
    listen 8081;
    server_name _;

    location / {
        proxy_pass http://10.52.252.10:80;

        proxy_set_header Host 10.52.252.10;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Create funnel to nginx
```
sudo tailscale funnel --https=8443 --bg http://127.0.0.1:8081

```
Create funnel to local Anthias web server
```
sudo tailscale funnel --https=443 --bg http://127.0.0.1:80

```

After creating a funnel Anthias is available at <br />
https://raspberrypi-4-anthias.tailccc4a6.ts.net <br />
and camera is available at <br />
https://raspberrypi-4-anthias.tailccc4a6.ts.net:8443

At one.com these DNS names are configured<br />
klubhus-tv.atpk3450.dk -> https://raspberrypi-4-anthias.tailccc4a6.ts.net <br />
webcam.atpk3450.dk -> https://raspberrypi-4-anthias.tailccc4a6.ts.net:8443<br />
