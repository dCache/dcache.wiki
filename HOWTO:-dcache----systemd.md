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

To (re)start/stop all dCache domains:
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

The dcache script it's subtly different to systemd. 
  ```dcache (start|stop|restart)
  ```
is not the same as
  ```systemctl (start|stop|restart) dcache.service```
but rather
  ```systemctl (start|stop|restart) dcache@someDomainName1.service
  systemctl (start|stop|restart) dcache@someDomainName2.service`
  `systemctl (start|stop|restart) dcache@someDomainName3.service`
for all domains that exist.

That means, if you do:
  `dcache start`
first, then systemd, who is actually in charge, thinks dcache.service is NOT running so anything that would use that unit (or systemctl stop dcache.service) wouldn't work as it should.

SUGGESTION:
Don't use the dcache script for starting/stopping/restarting anymore.

