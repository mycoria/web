---
description: "Connect two devices with Mycoria: start a router on each, ping one from the other, open a service and use names."
---

# Quick Start

Set up two devices, and they can reach each other.

## 1. Start a Router on Each Device

Replace `DE` with your country code, or in the US with your state, such as `US-DC`.

On Linux, Mycoria needs root for its network interface:

``` sh
curl -fL -o mycoria https://github.com/mycoria/mycoria/releases/latest/download/mycoria_linux_amd64
chmod +x mycoria
sudo ./mycoria config generate DE
sudo ./mycoria run
```

On Windows, download [`mycoria_windows_amd64.exe`](https://github.com/mycoria/mycoria/releases/latest/download/mycoria_windows_amd64.exe), put `wintun.dll` from [wintun.net](https://www.wintun.net/) next to it, and run as administrator:

``` powershell
.\mycoria_windows_amd64.exe config generate DE
.\mycoria_windows_amd64.exe run
```

For other processors, use one of these files: Linux [arm64](https://github.com/mycoria/mycoria/releases/latest/download/mycoria_linux_arm64) or [armv7](https://github.com/mycoria/mycoria/releases/latest/download/mycoria_linux_armv7), Windows [arm64](https://github.com/mycoria/mycoria/releases/latest/download/mycoria_windows_arm64.exe). You can also [verify the download](https://github.com/mycoria/mycoria#verifying-a-download) or [build from source](https://github.com/mycoria/mycoria#building).

## 2. Ping One Device From the Other

`config generate` printed the address of each device. The dashboard at `http://[fd00::b909]` shows it too, with your connections.

``` sh
ping <address of the other device>
```

Windows has a firewall of its own, which blocks incoming pings by default. If there is no reply from a Windows device, ping in the other direction, or allow _File and Printer Sharing (Echo Request - ICMPv6-In)_ in its firewall.

## 3. Open a Service and Use Names

Apart from pings, incoming connections are blocked until you allow them. To reach the device `home` by SSH, add SSH to the services and your laptop to the friends in the config on `home`. `config generate` printed where that file is. Its end should then look like this:

``` yaml
services:
    - name: ping # already there
      url: 'icmp6:'
      public: true
    - name: ssh
      url: 'tcp://:22'
      friends: true
friends:
    - name: laptop
      ip: <address of the laptop>
```

On the laptop, add `home` to `friends` in the same way: a friend's name is also its `.myco` name, so write it in lowercase. Restart both routers and run `ssh home.myco`. On Linux, `.myco` names [need some setup](install.md#dns-on-linux); the address always works.

## Good to Know

- __Country:__ it is part of your address, which keeps routing scalable. A wrong country makes your own routes worse. If you leave it out, `config generate` looks it up at reallyfreegeoip.org.
- __Config and key:__ they are stored in `~/.mycoria` of the user who runs the commands, here root. To use another directory, pass `--dir` to both commands. Keep the key private: it controls your address.
- __Clock:__ keep the clock of each device synchronized, for example with NTP. Routers refuse signed messages that are dated more than 15 minutes from their own clock.
- __First connection:__ it goes to `bootstrap.mycoria.org`. The router then finds others automatically.

To run Mycoria permanently, see [Install](install.md). For more settings, see [Configure](configure.md).
