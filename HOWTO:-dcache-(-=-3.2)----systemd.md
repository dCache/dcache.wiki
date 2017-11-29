Enabling dCache in systemd
--------------------------

The current systemd generator in dcache goes through the dcache configuration and generates the various dcache services: One global and sub-one per dcache domain.

```
$ sudo systemctl enable dcache.service
```

Starting/stopping/restarting dCache
-----------------------------------

Systemd superseeds some dcache subcommands. e.g., start, restart, stop.
caveat.

To (re)start/stop all all dCache domains:
```
systemctl (start|stop|restart) dcache.service
```

To operate on individual domain/cell domain:
```
systemctl (start|stop|restart) dcache@someDomainName.service
```

To see all domains /systemd units
```
sudo systemctl list-dependencies  dcache.service
```

Caveat: dcache script vs. systemd
---------------------------------

