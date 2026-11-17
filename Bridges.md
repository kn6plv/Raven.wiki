Bridges provide a mechanism to copy traffic to and from the Raven AREDN network to other networks. They allow AREDN nodes to appear on these network as if they were native nodes, and enable communication between these platforms.

Raven does **not** bridge traffic between bridges; that is, it **does not** copy traffic between Meshtastic and MeshCore. Raven can talk to Meshtastic or MeshCore, but it does not allow Meshtastic to talk to MeshCore.

# Supported Bridges

We currently support two bridges:

* Meshtastic
* MeshCore

It is only necessary to add one bridge of each type to an AREDN network to enable **all** Raven nodes to talk to those networks. One per Raven instance is not required.

# Encryption

Amateur radio transmissions must be unencrypted under 47 C.F.R. § 97.113(a)(4) of the Federal Communications Commission (FCC) rules, which explicitly prohibits amateur stations from transmitting "messages encoded for the purpose of obscuring their meaning". AREDN, as an amateur radio network, is an unencrypted network, and Raven only passes unencrypted traffic over it. Meshtastic and MeshCore are encrypted networks. So when traffic moves from these network to AREDN, it must be unencrypted. Similarly, when AREDN traffic passes to Meshtastic of MeshCore, the traffic must be encrypted. These transformations happen in the Bridges.

It is important to remember that, while Raven might given the illusion of encrypted and secure traffic when viewed from a Meshtastic of MeshCore device, messages on the AREDN network are always in the clear (unencrypted).
