Enabling dCache in systemd
--------------------------

The current systemd generator in dcache goes through the dcache configuration and generates the various dcache services: One global and sub-one per dcache domain.
'''
$ sudo systemctl enable dcache.service
Created symlink from /etc/systemd/system/default.target.wants/dcache.service to /lib/systemd/system/dcache.service.
$ sudo systemctl start dcache.service
$ sudo systemctl status dcache.service
● dcache.service - dCache
   Loaded: loaded (/lib/systemd/system/dcache.service; enabled; vendor preset: enabled)
   Active: active (exited) since Tue 2017-11-14 12:38:03 CET; 44s ago
  Process: 20503 ExecStart=/bin/true (code=exited, status=0/SUCCESS)
 Main PID: 20503 (code=exited, status=0/SUCCESS)
'''

Nov 14 12:38:03 bunsen.ndgf.org systemd[1]: Starting dCache...
Nov 14 12:38:03 bunsen.ndgf.org systemd[1]: Started dCache.


Starting/stopping/restarting dCache
-----------------------------------