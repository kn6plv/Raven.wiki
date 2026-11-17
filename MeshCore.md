# NOTE: These instructions are incomplete

You should only enable the MeshCore bridge if you have an appropriate MeshCore device connected to the LAN interface on your Raven node.

# MeshCore Bridge

## Firmware

Building an AREDN to MeshCore hardware bridge is, unfortunately, more involved than the Meshtastic bridge. By default, MeshCore does not provide any form of ethernet access. However, the official firmware (see https://github.com/meshcore-dev/MeshCore) does provide an option to receive and send packets via the serial port on a MeshCore node. This is what we will use to bridge to AREDN. (We are aware of [pyMC_core](https://github.com/rightup/pyMC_core) as another alternative, but we want to use the official MeshCore firmware.)

## Hardware

These instructions use the WisBlock system; specifically, the WisBlock Base (RAK19007) and the WisBlock Core (RAK4631) contain a pre-soldered RAK4630 (we specifically purchased this https://store.rokland.com/products/rak-wireless-wisblock-meshtastic-starter-kit which is sold for Meshtastic, but works fine for our purposes). This devices has a serial port available and is powered and programmed over USB. We also use a Raspberry Pi to support both remote programming and configuration support (via USB) of the MeshCore devices, as well as connecting to the serial port to send and receive MeshCore packets.

![MeshCoreBridge](https://github.com/user-attachments/assets/2c7bf923-471e-4d0b-9572-c0f63094652d)

The picture above shows the Raspberry Pi (hidden under a PoE HAT) connected to the WisBlock boards via a USB cable and 3-wire ribbon serial cable. The PoE HAT allows powering and communicating with the board over a single ethernet cable.

### Install MeshCore firmware

While the standard MeshCore software will relay received packets to the serial, and transmit packets received from the serial, MeshCore does not build firmware with serial enabled by default. Fortunately, other people make pre-built firmware images with serial enabled. See [https://stuff.cisien.com/firmware.html](https://stuff.cisien.com/firmware.html) for up-to-date firmware. We will use the firmware listed under __RAK_4631_REPEATER_BRIDGE_RS232_SERIAL1__

Flash this firmware using the standard MeshCore Flasher [https://meshcore.io/flasher](https://meshcore.io/flasher). When offered, select the custom firmware option and use the firmware downloaded from the above site.

### MeshCore Configuration

The MeshCore node must be configured. We use the Python tools to do this; see https://github.com/meshcore-dev/meshcore-cli. We will not go into detail on generally configuring a MeshCore node; there are other resources on the web to learn about that.

There are some extra configuration steps required to enable the bridge mode. Use the following commands to configure this:
```
meshcli -s /dev/ttyACM0 -r set bridge.enabled on
meshcli -s /dev/ttyACM0 -r set bridge.delay 500
meshcli -s /dev/ttyACM0 -r set bridge.source rx
```

After configuration we need to retrieve the node's public key, which we will need later. You can do this with the following command:
```
meshcli -s /dev/ttyACM0 -r get public.key
```

## Bridging Software

To copy MeshCore packets between the MeshCore node and the local network, the Raspberry Pi must run a Bridge application. The current version is available here https://github.com/kn6plv/MeshCore2Net and is written in JavaScript to run on NodeJS.

## Installation

### Install NodeJS

The are various ways you might install NodeJS on the Raspberry Pi, but we want to use the official instruction here - https://github.com/nvm-sh/nvm#installing-and-updating

Please run these as root so that NodeJS is installed in the correct location for the bridge service to find it.

### Install MeshCore2Net

Before installing and running the bridge, make sure that you have successfully installed NodeJS following the instructions above. You will also need to have installed `git`.

Now, to install and run the bridge, follow these steps:

```
cd /root
git clone https://github.com/kn6plv/MeshCore2Net.git
cd MeshCore2Net
./install.sh
```

Assuming everything goes well, the bridge will now be running, and will run as a service even after a reboot.

# Raven Configuration

To enable the MeshCore bridge, edit `raven.conf.override` (see [Advanced Configuration](Advanced-Configuration) for details) and add the following as a top-level JSON key:

```
"meshcore":
{
  "bridgekey": "<previously retrieved public key goes here>"
}
```

If the override file contains no other changes, it might look like this:

```
{
  "meshcore:
  {
    "bridgekey": "B16E9D4E970895DD5D2FD24809FF46EAF6651076492A056AA8C25642F2C79B9E"
  }
}
```

Restart Raven by typing `/etc/init.d/raven restart`.

Raven will now be configured to received MeshCore traffic from the MeshCore device connected to the node's LAN network, and will forward traffic to the same MeshCore device when necessary.