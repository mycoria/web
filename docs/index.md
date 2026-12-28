---
description: "Mycoria is an open source overlay network that gives each of your devices a permanent IPv6 address and encrypts the traffic between them end to end, on Linux and Windows."
---

<div class="opening" markdown>

# ![Mycoria](assets/mycoria-wordmark-light.svg#only-light){ width="448" height="108" } ![Mycoria](assets/mycoria-wordmark-dark.svg#only-dark){ width="448" height="108" } { #mycoria }

__A resilient network without a center.__  
Your address is your key. Your apps stay the same.

</div>

__Mycoria__ is an overlay network that gives each of your devices a permanent IPv6 address. It works wherever the device is, at home, on the road or in someone else's network, and with the programs that you already use. Traffic between devices is encrypted end to end. On each device, Mycoria runs as a _router_, which also forwards traffic for others.

``` sh
# Your server at home, from anywhere:
ping fd1f:2cf7:903:b50b:e4cb:5c4c:270e:360c
# The same server, by name:
ssh home.myco
```

The [quick start](quick-start.md) shows how to get there.

<div class="story" markdown>

![Trees and mushrooms that grow from one root](assets/roots-top-light.svg#only-light){ width="448" height="92" }
![Trees and mushrooms that grow from one root](assets/roots-top-dark.svg#only-dark){ width="448" height="92" }

In a forest, fungi and roots thrive together. Mycoria is named after this symbiosis, [mycorrhiza](https://en.wikipedia.org/wiki/Mycorrhiza), and grows alongside the networks and apps that you already use.

In the curious spirit of the early Internet, make it your safe place to explore, share and meet others, on your own terms: connections are encrypted end to end, and you open your door only as far as you like.

Everyone needs a safe network: individuals, families, teams and organizations.  
Mycoria is made for all of them.

![Roots that lead to one place](assets/roots-bottom-light.svg#only-light){ width="448" height="60" }
![Roots that lead to one place](assets/roots-bottom-dark.svg#only-dark){ width="448" height="60" }

</div>

## Why Mycoria

- __Your address is your key.__ A router creates a key pair and derives its address from the public key. Nobody assigns the address, there is no account, and routers can verify each other by it.
- __Your apps stay the same.__ To your device, Mycoria is a normal IPv6 network. SSH, browsers, web servers and any other program that supports IPv6 work with it unchanged, on Linux and Windows.
- __Encrypted end to end.__ Traffic is encrypted between the routers at its two ends, by default with [post-quantum cryptography](concept.md#cryptography).
- __Closed by default.__ Anyone can join the network, but that gives them no access to your devices. Incoming connections are blocked until you allow them: for friends, for single routers or for everyone.
- __Service discovery.__ When you open a service to everyone, you can also advertise it. Other routers then list it on their dashboard, without a central directory.
- __Resilient.__ Routers reach each other directly or through others, and use another route, if they know one, when a connection fails.

__What Mycoria does not hide:__ your address is permanent and shows your country. Routers on the path see the addresses of both ends, and others can learn which routers yours is connected to. Private addresses that change are planned, but not available yet.

__Status:__ Mycoria is young and its network is small. It runs on Linux and Windows, but not on macOS or phones. Two devices are all you need to get started.

[Continue reading about the concept.](concept.md)

## Dashboard Impressions

The overview shows your connections to other routers, and who your device talks to:

![Dashboard Overview](img/dashboard_overview_light.png#only-light){ loading=lazy }
![Dashboard Overview](img/dashboard_overview_dark.png#only-dark){ loading=lazy }

Discover lists the services that others advertise:

![Dashboard Discover](img/dashboard_discover_light.png#only-light){ loading=lazy }
![Dashboard Discover](img/dashboard_discover_dark.png#only-dark){ loading=lazy }

Domains are yours to assign, and Mycoria asks before it adds or changes one:

![Dashboard Domains](img/dashboard_domains_light.png#only-light){ loading=lazy }
![Dashboard Domains](img/dashboard_domains_dark.png#only-dark){ loading=lazy }

![Open New Domain](img/dashboard_open_new_domain_light.png#only-light){ loading=lazy }
![Open New Domain](img/dashboard_open_new_domain_dark.png#only-dark){ loading=lazy }

![Open Changed Domain](img/dashboard_open_changed_domain_light.png#only-light){ loading=lazy }
![Open Changed Domain](img/dashboard_open_changed_domain_dark.png#only-dark){ loading=lazy }

![Open Reserved Domain](img/dashboard_open_reserved_domain_light.png#only-light){ loading=lazy }
![Open Reserved Domain](img/dashboard_open_reserved_domain_dark.png#only-dark){ loading=lazy }

The routing table shows the ways to other routers:

![Dashboard Routing Table](img/dashboard_routing_table_light.png#only-light){ loading=lazy }
![Dashboard Routing Table](img/dashboard_routing_table_dark.png#only-dark){ loading=lazy }
