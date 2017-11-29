Enabling dCache in systemd
--------------------------

The current systemd generator in dcache goes through the dcache configuration and generates the various dcache services: One global and sub-one per dcache domain.

```
$ sudo systemctl enable dcache.service
Created symlink from /etc/systemd/system/default.target.wants/dcache.service to /lib/systemd/system/dcache.service.
```


Starting/stopping/restarting dCache
-----------------------------------