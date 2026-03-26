You should only enable the Meshtastic bridge if you have an appropriate Meshtastic device connected to the LAN interface on your Raven node.

# Meshtastic Bridge

## Hardware

... TODO ...

## Configuration

... TODO ...

# Raven Configuration

To enable the Meshtastic bridge, edit `raven.conf.override` (see [Advanced Configuration](Advanced-Configuration) for details) and add the following as a top-level JSON key:

```
"meshtastic": {}
```

If the override file contains no other changes it would look like this:

```
{
  "meshtastic: {}
}
```

Restart Raven by typing `/etc/init.d/raven restart`.

Raven will now be configured to received Meshtastic traffic from the Meshtastic device connected to the node's LAN network, and will forward traffic to the same Meshtastic device when necessary.