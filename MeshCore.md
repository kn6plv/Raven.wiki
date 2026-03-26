You should only enable the MeshCore bridge if you have an appropriate MeshCore device connected to the LAN interface on your Raven node.

# MeshCore Bridge

## Hardware

... TODO ...

## Configuration

... TODO ...

# Raven Configuration

To enable the MeshCore bridge, edit `raven.conf.override` (see [Advanced Configuration](Advanced-Configuration) for details) and add the following as a top-level JSON key:

```
"meshcore": {}
```

If the override file contains no other changes it would look like this:

```
{
  "meshcore: {}
}
```

Restart Raven by typing `/etc/init.d/raven restart`.

Raven will now be configured to received MeshCore traffic from the MeshCore device connected to the node's LAN network, and will forward traffic to the same MeshCore device when necessary.