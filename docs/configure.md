---
description: "The main settings in Mycoria's config file, explained in an example config."
---

# Configure

If you do not have a config file yet, generate the default config and an identity with:

``` sh
mycoria config generate # Auto-detect country using reallyfreegeoip.org.
# or
mycoria config generate XX # Replace XX with your country code. (US needs state: eg. US-DC)
```

!!! info "Why does Mycoria need my country code?"

    It's a vital part of the scalable routing concept.  
    [Read more about it here.](concept.md#scalable-routing)
    
    If you pick an incorrect one, it will undermine _your_ routing performance.

This writes two files into `~/.mycoria` of the user who runs it. Use the same user for `mycoria run`: on Linux root, on Windows an administrator. To use another directory, pass `--dir` to both commands.

- `config.yaml` holds all settings.
- `identity-solidv1.json` holds the _private_ key of the router's address. Keep it secret and do not share it.

Here is an example of a config with explanations. Take only the settings that you need, and restart the router to apply them:

``` yaml
router:
    # Select the identity of the router, by its cryptographic suite.
    # This is set by "mycoria config generate" and belongs to the identity file.
    # Configs from before v0.6 hold the identity in "address" instead,
    # including the _private_ key. This still works, if only the user who
    # runs the router has access to the config: chmod 600 config.yaml
    suite: SolidV1

    # Define with which suites the router encrypts traffic, by preference.
    # Use only LiteV1 on light devices and processors without AES instructions.
    # Defaults to this list.
    encryptionSuites:
        - SolidV1
        - LiteV1
        - ClassicV1

    # Define the "universe" the router is in.
    # Routers can only connect to other routers within the same universe.
    # You can use this to easily create own siloed Mycoria network.
    universe: test

    # Set a secret that every router in your universe must know to connect.
    # In case you want to stay alone.
    # While the universe name is shared in plain-text,
    # the universe secret itself never leaves the router.
    # Use a long, random one, for example from: openssl rand -hex 32
    universeSecret: <a long, random secret>

    # By default, Mycoria allows local traffic to any IP.
    # If you distrust content hosted within Mycoria, you can enable isolation.
    # If isolated, the router will only allow local traffic that goes friends.
    # The router will still help others in the network to route their traffic.
    isolate: true

    # Advertise how this router is reachable through IANA assigned IPs and names.
    iana:
        - "0.1.2.3"
        - "4.5.6.7"
        - example.com

    # Define to which routers this router should
    # always try to hold a connection to.
    connect:
        - "tcp://8.9.10.11:47369"
        - "tcp://example.org:47369"

    # Define on which ports (and protocols) the router listens.
    # Currently only tcp is supported, more will come. (WIP)
    listen:
        - tcp:47369

    # Enable the router to choose automatically to which other
    # routers it connects. It picks those that are nearest by address,
    # which reflects the country.
    autoConnect: true

    # Specify the minimum amount of connections that the router
    # should automatically connect to in order to improve network flow.
    # Enables autoConnect if defined.
    # Minimum is 1, Defaults to 2.
    minAutoConnect: 5

    # When the router has no other connection,
    # connect to one of these to bootstrap.
    # Remove this if you run your own universe.
    bootstrap:
        - tcp://bootstrap.mycoria.org:47369

    # Runs the router in stub mode. It will not relay router announcements
    # and will appear as a dead end to other routers.
    stub: true

    # Runs the router in lite mode. It will attempt to reduce any non-essential
    # activity and traffic.
    # Behavior will slightly change over time and also depends on other routers
    # playing along - do not use for workarounds.
    # Other routers will not send route announcements to lite routers, except if
    # they are lite routers themselves. This way, a group of lite routers can
    # live without the full routing table, but can't use source routing.
    lite: true

system:
    # Define the name of the tun interface.
    # The DNS setup on Linux expects this name, which is the default.
    tunName: mycoria

    # Set a custom MTU for the tun interface.
    # Values not accepted by your OS will prevent Mycoria from starting.
    tunMTU: 9000

    # Disables the TUN device, cutting of Mycoria from the network of the device.
    # Useful for relay only routers.
    # Also turns off the dashboard, unless you set apiListen, and .myco domains.
    disableTun: true

    # Set a custom IP and port for the API to listen on.
    # By default it listens on the internal Mycoria IP fd00::b909.
    # Use only an address that nobody else can reach, such as 127.0.0.1.
    apiListen: "127.0.0.1:80"

    # Chromium has a mechanism that disables IPv6 DNS queries if no IPv6
    # connectivity is detected. This prevents any Chromium-based browser from
    # sending IPv6 DNS queries to Mycoria for DNS resolution.
    # Mycoria uses the same check for IPv6 connectivity, and will add a fake
    # route to 2001:4860:4860::8888/128 in order to get Chromium to send IPv6 DNS
    # queries.
    # You can disable that behavior with this flag. 
    disableChromiumWorkaround: true

# By default, no incoming traffic from Mycoria
# to your device is allowed by the router.
# You will need to define the services you want to allow here.
services:

    # This is a public service, any other Mycoria router can access it.
    # This service allows pinging and is added by default.
    - name: ping
      url: 'icmp6:'
      public: true

    # You can also announce services for simple service discovery.
    - name: Project Status
      description: Website that shows the status of my project.
      url: 'http://my-project.myco/'
      public: true
      advertise: true

    # You can also allow services only for friends or a custom list of routers.
    - name: Secret Portal
      url: 'tcp://:81'
      # Allow all friends.
      friends: true
      # Allow a list of router IPs or friend names.
      for:
        - fd1f:14ed:bc18:ecb1:af00:9a2d:2a76:201d
        - alice

# Choose your friends wisely.
# Friends are used for simplified access control.
# You can only allow connections to friends with "isolate=true"
# You can only allow connections from friends to a service with "friends=true"
# If you have setup your DNS for Mycoria, you can also resolve their names.
# Use lowercase names for this.
friends:
    - name: alice # Resolves as alice.myco.
      ip: fd1f:2cd5:6feb:7aa7:d674:1b3c:c82c:dfc
    - name: bob # Resolves as bob.myco.
      ip: fd11:6e6d:b98a:538d:67e5:5244:8e98:9f6e

# You can also add any custom names for resolving.
# Be sure to point your DNS server at Mycoria for these records.
resolve:
    status.myco: fd00::b909
```
