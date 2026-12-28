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

#### Option 1: systemd-networkd

Create this file

``` sh
/etc/systemd/network/mycoria.network
```

with the following contents:

``` ini
[Match]
Name=mycoria

[Network]
DNS=fd00::b909
Domains=~myco
```

To make sure the changes are picked up do:

```sh
sudo networkctl reload
```

#### Option 2: systemd-resolved

Create this file

``` sh
/etc/systemd/resolved.conf.d/mycoria.conf
```

with the following contents:

``` ini
[Resolve]
DNS=fd00::b909
Domains=~myco
```

To make sure the changes are picked up do:

```sh
sudo systemctl restart systemd-resolved
```

Note: If you have another global resolver configured, make sure it has `Domains=~.` set for better compatibility. Otherwise all queries might be first routed to mycoria and then your other resolver. It still works, but you loose a couple milliseconds.

#### Option 3: NetworkManager

``` sh
nmcli connection modify mycoria ipv6.dns "fd00::b909"
nmcli connection modify mycoria ipv6.dns-search "myco"
nmcli connection modify mycoria ipv6.dns-options "inet6 timeout:1 attempts:1"
nmcli connection modify mycoria ipv6.dns-priority "1000"

# Check interface settings with:
nmcli connection show mycoria
# Check full status with
nmcli
```

If this does not work or you have multiple mycoria interfaces in nmcli, try resetting the NetworkManager interface settings for mycoria:

``` sh
nmcli connection delete mycoria
sudo rm /etc/NetworkManager/system-connections/mycoria.nmconnection
```

#### Option 4: IPv6 Router Advertisements (ND/SLAAC)

Mycoria sends router advertisements that advertise the DNS server (RDNSS) and the `.myco` domain (DNSSL).  
If you can make your Linux accept these, everything _might_ auto-configure.

Starting point:  

``` sh
sudo sysctl -w net.ipv6.conf.mycoria.accept_ra=1
```

_The rest is up to you._

#### Option 5: Portmaster

If you are using [Portmaster](https://safing.io/), you can simply add this to the configured DNS Servers:

``` urlencoded
dns://[fd00::b909]?name=Mycoria&search=myco&search-only
```
