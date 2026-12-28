---
description: "Mycoria configurations to copy: a server at home, low-end devices, relays, public services, private use and separate networks."
---

# Examples

Easy starters for common use cases.  
Don't forget to lookup the configuration options for more details.

Add them to the config that `mycoria config generate` wrote. If a section, such as `services:`, is already there, add to it instead of repeating it, with the same indentation. Restart the router to apply the changes.


## Connect to Your Server at Home (Behind NAT/FW)

Access your server at home from anywhere, regardless of NAT or firewall.

On the server:

``` yaml
services:
    - name: my-service # This is your service
      url: 'tcp://:80' # For service listening on [::]:80
      friends: true

friends:
    - name: laptop # This is your laptop
      ip: fd1f:2cd5:6feb:7aa7:d674:1b3c:c82c:dfc
```

On the laptop:

``` yaml
friends:
    - name: server # This is your server at home
      ip: fd1f:2cf7:903:b50b:e4cb:5c4c:270e:360c
```

The laptop then finds it at `http://server.myco/`. On Linux, `.myco` domains [need some setup](install.md#dns-on-linux).

See the [configuration reference](configure.md) for more details.


## Run Mycoria on a Low End Device

You can tweak Mycoria to make it run smooth on low end devices:

``` yaml
router:
    # Do not relay route announcements to suppres relay traffic.
    stub: true

    # Ask routers not to send route announcements to this router.
    # Reduces load on device.
    # At time of writing, cannot use source routing due to missing information.
    # Only recommended for servers, not clients.
    lite: true

    # Encrypt traffic with the suite for light devices.
    encryptionSuites:
        - LiteV1
```

See the [configuration reference](configure.md) for more details.


## Pure Relay – Without Network Access

If you want to support the Mycoria network, but want to make sure that the Mycoria network cannot access your server in any way, you can simply disable the tun interface:

``` yaml
system:
    # Disables the TUN device, cutting of Mycoria from the network of the device.
    disableTun: true
```

This also turns off the dashboard, unless you set `apiListen`, and `.myco` domains.

See the [configuration reference](configure.md) for more details.


## Run a Public Service on Mycoria

If you want to run a public service available to all other Mycoria users, you can also advertise it so others can find it through the router dashboard:

``` yaml
services:
    - name: My Awesome Service
      description: Awesome service does awesome things.
      url: 'http://awesome-service.myco/'
      public: true
      advertise: true
```

See the [configuration reference](configure.md) for more details.


## Use Mycoria Privately

If you're not interested in connecting to other parties within Mycoria, you can keep your device to themselves by adding them as `friends:` and setting `isolate: true`, as well as adding `friends: true` to all your defined services:

``` yaml
router:
    isolate: true

services:
    - name: ping # Replaces the public ping that is already there.
      url: 'icmp6:'
      friends: true

friends:
    - name: alice
      ip: fd1f:2cd5:6feb:7aa7:d674:1b3c:c82c:dfc
```

This way, you can still use the global Mycoria network for routing, connectivity and relaying your own traffic, but you do not send any traffic to any other Mycoria routers, and do not allow any other routers to access your defined services.

See the [configuration reference](configure.md) for more details.


## Run a Separate Mycoria Network

If you do not want to connect to any other Mycoria router whatsoever, you can do so by creating your own universe:

``` yaml
router:
    universe: my private network

    # Use a long, random secret, for example from: openssl rand -hex 32
    universeSecret: <a long, random secret>

    # Connect to one of your own routers, which this one can reach.
    connect:
        - tcp://192.168.1.5:47369
```

Set the same universe and secret on all of your routers. Also remove `bootstrap` from their configs, as they would otherwise contact the public bootstrap router whenever they have no other connection.

See the [configuration reference](configure.md) for more details.
