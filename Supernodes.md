By default, Raven only shares traffic within the local AREDN network, and not to other AREDN networks. If you want to share traffic with other AREDN meshes, you must install Raven on your local Supernode.

# Installing on a Supernode

Raven should be installed on a Supernode just as you would normally install it (see the [here](Installation) for details). It will automatically recognize that it has been installed on a Supernode and reconfigure itself appropriately. There are no extra configuration steps.

## Restrictions

1. When installed on a Supernode, any Meshtastic or MeshCore configuration will be ignored. A Supernode instance cannot act as a bridge.
2. A Supernode cannot act as a text store (see [Text Stores](Text-Stores).
3. You can send messages just like a normal Raven instance; but it is probably best not to do that.

# In Use

Raven on a Supernode will relay messages from your local AREDN mesh to other Raven instances on other meshes. However, this is only active if those meshes also have a Raven Supernode instance.