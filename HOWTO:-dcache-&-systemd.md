**Obsolete documentation**

This wiki contains various bits of information that have meanwhile been integrated into our main body of documentation, [The dCache Book](https://www.dcache.org/manuals/Book-5.0/). These texts will be removed from here during early 2019 in order to avoid fragmentation of the documentation.

***


Enabling dCache in systemd
--------------------------

The current systemd generator in dcache goes through the dcache configuration and generates the various dcache services: One global and sub-one per dcache domain.

```
$ sudo systemctl enable dcache.service
```

Starting/stopping/restarting dCache
-----------------------------------

Systemd superseeds some dcache subcommands. e.g., start, restart, stop, watchdog.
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

Changing configuration
----------------------

When you change some dCache configuration, you may need to have the
dynamic systemd units get regenerated, which is done by e.g.,
```
systemctl daemon-reload
```
Examples of when this is necessary:
* whenever you add/remove/rename domains in the dcache config
* whenever you want to change a small number of (as of now still)
  dCache options, which are used in these unit files, most prominently
  dcache.user.

See /lib/systemd/system-generators/dcache-generator for a list of all dcache config options that are used in there. In all other cases it shouldn't be necessary.

Caveat: dcache script vs. systemd
---------------------------------

The dcache script it's subtly different to systemd. 
```
dcache (start|stop|restart)
```
is not the same as
```
systemctl (start|stop|restart) dcache.service
```
but rather
```
systemctl (start|stop|restart) dcache@someDomainName1.service
systemctl (start|stop|restart) dcache@someDomainName2.service
systemctl (start|stop|restart) dcache@someDomainName3.service
```

for all domains that exist.

That means, if you do `dcache start` first, then systemd, which is actually in charge, thinks dcache.service is NOT running so anything that would use that unit (or systemctl stop dcache.service) wouldn't work as it should.

**SUGGESTION**
Don't use the dcache script for starting/stopping/restarting anymore.

Logging in journald
-------------------

All services systems starts have their stdout/stderr connected to journald. dCache, with the default logback config, should writes to stdout/err and systemd picks up, hands it over to journal.  

To tail log of the dcache.service
```
$ sudo journalctl -f  -u dcache.service
```

To tail log of a specific domain
```
$ sudo journalctl -u dcache@dCacheDomain.service -f
```

**Caveat:** This does not include the billing, access or event log files, which are still written by dCache itself, respectively logback.

Logging in /var/log/dcache/
---------------------------

Having the logs in `/var/log/dcache/` is still possible but needs to be configured between journald and rsyslog. 

`/etc/systemd/journald.conf` should have `ForwardToSyslog` to `yes`. 

The `/etc/rsyslog.d/30-dcache.conf` file will forward the log in in `/var/log/dcache/someDomainName.log`
and `/etc/logrotate.d/dcache` will operate the log rotation of any  `/var/log/dcache/*.log` files.

**Warming:** This also means `/var/log/dcache/someDomainName.log` are now managed by rsyslogd.
Deleting these log files, without restarting/HUPing rsyslogd will have rsyslogd continue to write to the deleted inode.


