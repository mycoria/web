---
description: "Answers about Mycoria: how it differs from a VPN, what others can see, who can reach your device, open ports, updates, and what to do when something does not work."
---

# FAQ

If your question is not here, ask it in the [discussions on GitHub](https://github.com/mycoria/mycoria/discussions).

## Understanding Mycoria

### Is Mycoria a VPN?

It is similar: your devices get addresses of their own, and the traffic between them is encrypted. But there is no VPN server that you have to run or trust.

Mycoria is not for browsing the Internet through someone else's connection. Only traffic to Mycoria addresses goes through Mycoria, everything else takes its usual way. Websites still see your IP address.

### Is Mycoria Anonymous?

No. Routers that forward your traffic cannot read it, but they see which two Mycoria addresses it is between. Your address is permanent and shows your country. The routers that yours connects to also see its IP address, and everyone sees the addresses that your config lists under [`iana`](#do-i-need-to-configure-iana-ips). Others can also learn which routers yours is connected to.

### Is There a Central Server?

No. A new router finds its first connection through `bootstrap.mycoria.org`. After that, it only goes back there when it has no other connection, and tries the routers that it remembers first. You can also connect to routers of your choice, with [`connect`](configure.md) under `router`.

### Who Can Reach My Device?

Everyone on the network can ping it. Everything else is blocked until you allow it under `services`: for friends, for single routers or for everyone. You can also [limit pings to friends](examples.md#use-mycoria-privately).

### Do Others Send Traffic Through My Router?

They can. Routers forward traffic for each other, which gives everyone more routes. This gives nobody access to your device. If you do not want it, set [`stub: true`](configure.md) under `router`.

### Can Two Devices Behind NAT Reach Each Other?

Yes, through a router that both can connect to. That can be a public one, or one of your own on a small server. You do not have to open a port at home.

### Why Does Mycoria Need My Country?

It becomes part of your address, so that routers near each other have similar addresses. This [keeps routing scalable](concept.md#scalable-routing).

You can keep your address when you travel. If you move to another country for good, a new address gives you better routes.

### Does My Address Change?

No. It belongs to your key, not to your location or your provider. Back up the directory with your config, by default `~/.mycoria` of the user who runs the router. It also holds the key, without which nobody can restore your address. Keep the copy private: whoever has the key can use your address.

Use each key on one device only.

### Do I Need IPv6 From My Provider?

No, routers also connect to each other over IPv4. But Mycoria addresses are IPv6 addresses, so IPv6 must be turned on in your system, and your programs must support it.

### Which Systems Does It Run On?

Linux and Windows, but not macOS or phones. Every device needs its own router: a router does not connect the other devices in its network.

## Setup

### Do I Need to Open a Port?

No. But if others can connect to your router, everyone gets more routes. For that, allow TCP port 47369 in your firewall. If the device is behind a NAT, also forward the port to it, and add your public IP address or domain to [`iana`](#do-i-need-to-configure-iana-ips), as Mycoria cannot find it by itself.

### Do I Need To Configure IANA IPs?

No, IANA IPs are optional!

IANA IPs are just useful so that other Mycoria routers can connect to your router via the Internet. Routers near yours can then also connect to it automatically.

If your device has public IPs, `mycoria config generate` adds them to the config, as `iana` under `router`. Your router announces them to the network. Remove them if you do not want that.

### How Do I See Whether It Works?

Open the dashboard at `http://[fd00::b909]`. If there is a router under _Peerings_, yours is connected. Then ping your other device by its address.

### How Do I Update?

Stop the router, replace the program with the [latest release](https://github.com/mycoria/mycoria/releases), and start it again. Your config and your address stay the same. Read the release notes first: routers of v0.6 do not connect to v0.5, for example.

## Troubleshooting

### My Router Does Not Connect

- __Clock:__ routers refuse messages that are dated more than 15 minutes from their own clock. Synchronize yours, for example with NTP.
- __Firewall:__ the router must be able to make outgoing connections to TCP port 47369.
- __Universe:__ routers only connect if `universe` and `universeSecret`, under `router`, are the same on both.

### Ping Works, but My Service Does Not

Try to connect, then look at _Connections_ on the dashboard of the device that you connect from:

- __access denied:__ the other router does not allow it. Add the service to its config, and if it is only for friends, also your router's address to its `friends`. Then restart it.
- __prohibited:__ your own router only allows connections to friends, because of `isolate: true` under `router`.
- __allowed:__ the routers are fine. The program must listen on IPv6, `[::]`, and not only on `127.0.0.1` or `0.0.0.0`. The firewall of the other device must allow it, too.

### Names Ending in .myco Do Not Work

On Linux, they [need some setup](install.md#dns-on-linux). In a browser, type the whole address, such as `http://home.myco/`, or it may start a search. If your browser uses its own DNS server ("secure DNS"), turn that off.

Names are not shared between devices. You set them on each device: under `friends`, with the name in lowercase, under `resolve` or on the dashboard.

### Permission Denied

Mycoria needs root on Linux and an administrator on Windows for its network interface. If root gets `set primary address: permission denied`, IPv6 is turned off. This must print `0`:

``` sh
cat /proc/sys/net/ipv6/conf/default/disable_ipv6
```

If it prints `1`, turn IPv6 on:

``` sh
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=0
```

So that it stays on, also remove the setting that turns it off, usually from `/etc/sysctl.conf` or a file in `/etc/sysctl.d/`.

### Invalid Country Code

Use the two-letter code in capital letters, such as `GB` for the United Kingdom. In the US, add your state: `US-NY`.

### No Config Found

The config is in `~/.mycoria` of the user who ran `mycoria config generate`. With `sudo`, that is root. Run both commands as the same user, or pass the same `--dir` to both.

### My Change to the Config Has No Effect

Restart the router. If that does not help, compare the names of the settings and their indentation with [the example](configure.md): the router ignores settings that it does not know.
