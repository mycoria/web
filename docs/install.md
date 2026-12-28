---
description: "How to install Mycoria on Linux and Windows, and on Linux, run it as a service and set up .myco names."
---

# Install

## Packages

On Linux, Mycoria also runs [as a container](https://github.com/mycoria/mycoria#container-image).

_We haven't packaged Mycoria yet for any platform. If you want to help out, it is much appreciated. Specifically, we are looking for help with packaging for Windows WinGet, .deb, .rpm and inclusion in Linux distros._

## Manual Install

!!! tip "More platforms are planned, help is welcome!"

!!! info "Do you already have a Mycoria address?"

    `config generate` creates a new identity, and with it a new address. To keep yours, skip that step:

    - __Quick start on Windows:__ your config and identity are already in the right place.
    - __Quick start on Linux:__ stop that router and move its files instead: `mv /root/.mycoria/* /opt/mycoria/`
    - __Mycoria v0.5:__ routers of v0.5 do not connect with newer ones. Update all of yours, as the [release notes](https://github.com/mycoria/mycoria/releases/tag/v0.6.0) describe.

### Windows (amd64, arm64)

Install with powershell as Admin:

``` powershell
# Go to destination where you want to install Mycoria

# Download latest release
Invoke-WebRequest -Uri "https://github.com/mycoria/mycoria/releases/latest/download/mycoria_windows_amd64.exe" -OutFile "mycoria.exe"
# Or, download arm64 version:
# Invoke-WebRequest -Uri "https://github.com/mycoria/mycoria/releases/latest/download/mycoria_windows_arm64.exe" -OutFile "mycoria.exe"

# Generate config file and identity, in .mycoria in your user profile.
# Add your country code, such as DE or US-DC.
# Without it, Mycoria looks it up at reallyfreegeoip.org.
.\mycoria.exe config generate

# Install and enable systemd service
# WIP...
```

!!! info "Required Dependency for Windows"

    Mycoria requires WinTun. [Download it here](https://www.wintun.net/) and place `wintun.dll` in the same directory as mycoria.exe

### Linux (amd64, arm64, armv7)

Install as root:

``` sh
# Create a private directory, as it will hold the key.
mkdir -m 700 /opt/mycoria

# Download binary.
wget https://github.com/mycoria/mycoria/releases/latest/download/mycoria_linux_amd64 -O /opt/mycoria/mycoria
# Or, download for a different architecture:
# arm64: wget https://github.com/mycoria/mycoria/releases/latest/download/mycoria_linux_arm64 -O /opt/mycoria/mycoria
# armv7: wget https://github.com/mycoria/mycoria/releases/latest/download/mycoria_linux_armv7 -O /opt/mycoria/mycoria
chmod +x /opt/mycoria/mycoria

# Generate config file and identity.
# Add your country code, such as DE or US-DC.
# Without it, Mycoria looks it up at reallyfreegeoip.org.
/opt/mycoria/mycoria config generate --dir /opt/mycoria

# Install and enable systemd service
curl https://raw.githubusercontent.com/mycoria/mycoria/master/packaging/mycoria.service | sudo tee /etc/systemd/system/mycoria.service
systemctl enable mycoria # Start at boot.
systemctl start mycoria # Start now.
journalctl -fu mycoria # Live-view logs.

# Check status
# Open Dashboard in Browser: http://[fd00::b909]

# Or, check status with curl:
# View router ID and version
curl [fd00::b909]
# View routing table
curl [fd00::b909]/table
```

!!! info "Why does Mycoria need my country code?"

    It's a vital part of the scalable routing concept.  
    [Read more about it here.](concept.md#scalable-routing)
    
    If you pick an incorrect one, it will undermine _your_ routing performance.

### DNS on Linux

In order to use `.myco` domains, you need to tell Linux to resolve `.myco` using Mycoria.

As there are so many different systems and configuration options, help here is much appreciated.  
(This is such a mess on Linux - we probably won't try to auto-configure this until it gets better.)

Which option fits your system?

- If you use Portmaster, use option 4.
- If `resolvectl status` shows `resolv.conf mode: stub`, as on Ubuntu, use option 2. If systemd-networkd manages your network, as on many servers, option 1 works too.
- If not, and NetworkManager manages your network, as on a Debian desktop, use option 3.
- Otherwise, let a DNS server on the same computer forward `.myco` to `fd00::b909`, or use the addresses directly.

Create the files as root. Afterwards, `getent hosts router.myco` should print `fd00::b909`, and the dashboard opens at `http://router.myco/`.

#### Option 1: systemd-networkd

This needs systemd-resolved too. Create this file:

``` ini title="/etc/systemd/network/mycoria.network"
[Match]
Name=mycoria

[Network]
DNS=fd00::b909
Domains=~myco
# Keep what Mycoria sets, such as its address. systemd-networkd removes it otherwise.
KeepConfiguration=yes
# Don't wait for router advertisements, as this can delay the boot.
IPv6AcceptRA=no
```

To make sure the changes are picked up do:

```sh
sudo networkctl reload
```

#### Option 2: systemd-resolved

This works with any network manager. Create this file:

``` ini title="/etc/systemd/system/mycoria-dns.service"
[Unit]
Description=Resolve .myco domains with Mycoria
BindsTo=sys-subsystem-net-devices-mycoria.device
After=sys-subsystem-net-devices-mycoria.device systemd-resolved.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=resolvectl dns mycoria fd00::b909
ExecStart=resolvectl domain mycoria ~myco

[Install]
WantedBy=sys-subsystem-net-devices-mycoria.device
```

Then enable it while Mycoria is running:

```sh
sudo systemctl enable --now mycoria-dns
```

Note: this may warn about a "non-existent unit". That is fine, as systemd creates it together with Mycoria's interface.

#### Option 3: NetworkManager with dnsmasq

This is for systems without systemd-resolved. NetworkManager starts dnsmasq, which sends `.myco` to Mycoria and everything else to your usual DNS servers. Install it first:

``` sh
# On other systems, the package is often called dnsmasq.
sudo apt install dnsmasq-base
```

Then create these two files:

``` ini title="/etc/NetworkManager/conf.d/mycoria.conf"
[main]
dns=dnsmasq
```

``` ini title="/etc/NetworkManager/dnsmasq.d/mycoria.conf"
server=/myco/fd00::b909
```

To make sure the changes are picked up do:

``` sh
sudo systemctl restart NetworkManager
```

#### Option 4: Portmaster

If you are using [Portmaster](https://safing.io/), you can simply add this to the configured DNS Servers:

``` urlencoded
dns://[fd00::b909]?name=Mycoria&search=myco&search-only
```
