#### GET LOCALITY

Returns the media types on which the file is currently stored.

##### USAGE:

    cat ".(get)(<filename>)(locality)"

##### RETURNS:

* ``ONLINE``:                  stored on disk
* ``NEARLINE``:                requires staging or data replication before open succeeds
* ``ONLINE_AND_NEARLINE``:     stored both on disk and tape
* ``UNAVAILABLE``:             not stored on any media (i.e., lost)

##### EXAMPLE:

    >> cat ".(get)(test_file-Thu_Oct_23_10:39:37_CDT_2014-109)(locality)"
    >> ONLINE_AND_NEARLINE

##### NOTES:

Currently, the NFS client sends 'localhost' to the poolmanager as its hostname (the protocol match defaults to '*/*').  SRM does something similar. In the future this may be modified to send the actual IP address of the client.

There are no guarantees concerning future availability of the file; in particular, ONLINE_AND_NEARLINE may revert back to NEARLINE at any time unless the file is pinned.

***

#### GET CHECKSUM(S)

Get checksum types and checksums for a given file. 

##### USAGE:

    cat ".(get)(<filename>)(checksum[s])"

##### RETURNS:

A comma-delimited list of `type:value` pairs for all checksums stored in the database.  The valid stored checksum types are `ADLER32`, `MD4` and `MD5`.

##### EXAMPLE:

    >> cat ".(get)(test_file-Thu_Oct_23_10:39:37_CDT_2014-109)(checksums)"
    >> ADLER32:66300001

***

#### PIN/STAGE

Allows users to pin or stage files.

##### USAGE:

    touch ".(fset)(<filename>)(<operation>)(<duration>)(<units>)"

##### OPTIONS:

``operation`` can be replaced by:

* ``pin``
* ``stage`` 
* ``bringonline``

These are equivalent options.

``duration`` must be 0 or a positive integer; 0 will unpin the file.

``unit`` can be replaced by:

* ``SECONDS`` 
* ``MINUTES`` 
* ``HOURS`` 
* ``DAYS``

This argument is optional and defaults to ``SECONDS``.

##### EXAMPLES:

Pin file for one minute:

    >> touch ".(fset)(test_file-Thu_Oct_23_10:39:37_CDT_2014-109)(pin)(60)"

Pin file for two minutes:

    >> touch ".(fset)(test_file-Thu_Oct_23_10:39:32_CDT_2014-418)(pin)(2)(MINUTES)"

Remove pins on the file:

    >> touch ".(fset)(test_file-Thu_Oct_23_10:39:32_CDT_2014-418)(pin)(0)"

For further explanation of pinning, see For an explanation of pinning, see [Pinning Files to a Pool](https://www.dcache.org/manuals/Book-2.16/Book-fhs.shtml#cb-pool-pin).