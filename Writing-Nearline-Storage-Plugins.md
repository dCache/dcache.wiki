Work In Progress

# Nearline Storage Plugins

Pools may copy files to nearline storage (flush) such as tape and recall those files at a later point (stage). To interface with such nearline storages, a driver is needed. The default driver shipped with dCache merely calls out to a configurable script. Although such scripts are easy to develop, the requirement to call out to an external script for every file being flushed to nearline storage or staged from nearline storage significantly limits the scalability of this approach. In particular for tape systems it is crucial to batch together recalls from tapes to minimize tape mounts, however a script invocation per file limits how many files can be recalled at a time.

dCache has a third party accessible plugin system. One of the pluggable components is the nearline storage interface.

## Nearline Requests

A nearline storage drive must support three types of requests: flush to the nearline storage, stage from the nearline storage, and removal of a file from a nearline storage. dCache calls out to the driver providing a corresponding request object, either [`org.dcache.pool.nearline.spi.FlushRequest`](https://github.com/dCache/dcache/blob/master/modules/dcache-nearline-spi/src/main/java/org/dcache/pool/nearline/spi/FlushRequest), [`org.dcache.pool.nearline.spi.StageRequest`](https://github.com/dCache/dcache/blob/master/modules/dcache-nearline-spi/src/main/java/org/dcache/pool/nearline/spi/StageRequest.java), or [`org.dcache.pool.nearline.spi.NearlineStorageProvider`](https://github.com/dCache/dcache/blob/master/modules/dcache-nearline-spi/src/main/java/org/dcache/pool/nearline/spi/RemoveRequest.java). The request object describes the file that is to be flushed, staged or removed, and acts as a callback through which the driver reports progress, completion or failure of the request.

Each request object has a unique ID and dCache may cancel a nearline request at any time using this ID.

## Data Access

In dCache, a physical copy of a logical file is called a replica. Thus pools contain replicas. It is the responsibility of the nearline storage driver to copy replicas from the pool to the nearline storage and to copy replicas back from the nearline storage into the pool. 

Traditionally, dCache pools have stored replicas in the local file system, and a flush or stage request would refer to the replica in the local file system by path. Starting with dCache 2.17, replica store plugins may provide alternative backends such as CEPH and thus replicas in a pool may not be accessible through the local file system. For this reason, dCache 2.17 and newer identify the replica in the pool by URI. Unless an alternative replica store is used, such a URI will always use the `file:` scheme. If compatibility with versions earlier than 2.17 is desired, a driver should refrain from using the `getReplicaUri` method.





## Request Lifecycle

From the point of view of dCache, the request goes through three steps: QUEUED, ACTIVE and then either COMPLETE or FAILED.  It is the responsibility of the driver to queue and schedule requests as appropriate. This is because only the driver knows e.g. the tape layout and can schedule requests to minimize tape mounts. The driver must however issue the appropriate callbacks to dCache to signal the transition from QUEUED to ACTIVE and from ACTIVE to either COMPLETED or FAILED.

Upon activating a request, the driver must be prepared that dCache aborts the operation. E.g. upon flushing a file, dCache will verify that the file still exists in the name space and if not will abort the flush. Similarly, a driver must be prepared that the activation is not instantaneous. E.g. upon staging a file from tape, the pool does not reserves space for the file until the stage is activated and thus activation may block until space becomes available (files are garbage collected or previously staged files are migrated away from the pool). For this reason the activation callback is asynchronous, providing a `ListenableFuture` as a result. The driver can obtain the result of the activation from this future once it is available.

## The Nearline Storage SPI



A third party plugin must implement two interfaces: An implementation of [`org.dcache.pool.nearline.spi.NearlineStorageProvider`](https://github.com/dCache/dcache/blob/master/modules/dcache-nearline-spi/src/main/java/org/dcache/pool/nearline/spi/NearlineStorageProvider.java) acts as a loader or factory for the nearline storage, while [`org.dcache.pool.nearline.spi.NearlineStorage`](https://github.com/dCache/dcache/blob/master/modules/dcache-nearline-spi/src/main/java/org/dcache/pool/nearline/spi/NearlineStorage.java) is that actual driver instance.

dCache uses the Java service loader facility to discover plugins. To make the plugin discoverable by dCache, generate a jar containing the compiled classes and a file called `META-INF/services/org.dcache.pool.nearline.spi.NearlineStorageProvider` containing the fully qualified class name of the `NearlineStorageProvider` implementation. Place this jar in a sub-directory underneath `/usr/local/share/dcache/plugins/`. After restarting a dCache pool, the driver should be visible in the admin shell.

To simplify setting up the basic structure of a nearline storage plugin, we provide a Maven archetype. See below for further details.

While the `NearlineStorageProvider` interface is trivial to implement, the `NearlineStorage` is more daunting. The three main methods are `flush`, `stage`, and `remove`. Each accepts a number of request objects that both describe the file being flushed, staged, or removed and acts as a callback to signal progress, completion or failure.

It is the task of the nearline storage plugin 


