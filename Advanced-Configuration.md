Raven offers a number of advanced configuration options not available via the UI. For most people, there is no need to modify these, but in some cases making changes is necessary.

## raven.conf.override

Raven is configured using the configuration files `raven.conf` and `raven.conf.override`. Both files are located on the node in the `/usr/local/raven` directory. The user should *only* change the `raven.conf.override` file as `raven.conf` will be overwritten whenever Raven is updated.

If `raven.conf.override` does not exist when you need to modify it, you should create it first. By default the contents should be:
```
{
}
```
as this is a JSON file.
