By default, Raven stores messages in Flash, and images in RAM. Images are considered ephemeral and are removed to make space and - of course - don't survive reboots. Messages in Flash will survive both reboots and firmware upgrades.

As Flash has a limited lifetimes (NOR is typically good for 100,000+ updates and keeps its data for 20+ years), there is concern that Raven will quickly exhaust Flash memory. Raven updates Flash infrequently (and not at all if no messages are received). Messages are very small compared to available Flash, and Flash is written using a leveling algorithm (essentially, a written Flash block is not reused until all the other Flash has been used first). We estimate Flash wear to be, conservatively, about 50 years before issues occur. This far exceeds the expected lifetime of both the Flash memory and the node itself.

# Messages stored in RAM

Despite the above, there is an option to store messages in RAM. To do this, you will need to edit the Raven configuration by hand (see [Advanced Configuration](https://github.com/kn6plv/Raven/wiki/Memory-Use/Advanced-Configuration%5D) for details on how to do this) by adding the following:
```
"messages": {
  "ram": true
}
```
A couple of things to note:
1. Messages will not survive reboots or upgrades; however, if your Mesh is running Text Store nodes (see [Text Stores](Text-Stores)) these messages will be restored when Raven restarts.
2. Only channel messages are restored. Personal, Direct Messages are never stored on another node, so they cannot be restored.