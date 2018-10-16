## DESIGN CONSIDERATIONS

We begin by noting the following:

1. using the `PEMCredential` currently generated from the host certificate has the disadvantage that all pool DNs must be distributed to all the grid-mapfiles used by all the SLAC servers we would transfer files from into dCache.  
1. SLAC is working on delegation from the `xrdcp` client, which presumably would pass the credential in some form in the request; hence extraction will probably be done on the door, because after redirect to the pool, the xrdcp client will not be using GSI.
1. this means that in order to facilitate the change from an intermediate solution (using the delegation service) to using the proxy given us by `xrdcp`, it makes most sense to implement the extraction in the door, and pass the credential in serialized form via message (or as part of a serialized object contained in the message) to the pool's mover.  A good candidate for this is the `ProtocolInfo` object, which is constructed by the `Transfer` and given to the pool mover via a message.

## HOW TO IMPLEMENT

Webdav currently makes use of the delegation service by injecting the client into the 3rd-party-copy-filter:

```
<bean id="credential-service-stub" class="org.dcache.cells.CellStub">
      <description>Credential service communication stub</description>
      <property name="destination" value="${webdav.credential-service.topic}"/>
      <property name="timeout" value="${webdav.credential-service.timeout}"/>
      <property name="timeoutUnit" value="${webdav.credential-service.timeout.unit}"/>
  </bean>
...
<bean id="credential-service-client" class="org.dcache.webdav.transfer.CredentialServiceClient">
      <description>Client for credential service</description>
      <property name="topicStub" ref="credential-service-stub"/>
</bean>
...
<bean id="3rd-party-copy-filter" class="org.dcache.webdav.transfer.CopyFilter">
      <description>Handles requests for 3rd-party copies</description>
      <property name="credentialServiceClient" ref="credential-service-client"/>
      ...
  </bean>
```
Similarly, we can make this client available to the Xrootd server:

```
<bean id="server" class="org.dcache.xrootd.door.NettyXrootdServer"
        init-method="start" destroy-method="stop">
    <description>Netty based Xrootd service</description>
    ...
    <bean id="credential-service-client" class="org.dcache.webdav.transfer.CredentialServiceClient">
      <description>Client for credential service</description>
      <property name="topicStub" ref="credential-service-stub"/>
    </bean>
```

Placing the client in the server makes it available for further injection into the appropriate authentication handler, since it is the server which builds the channel pipeline:

```
ServerBootstrap bootstrap = new ServerBootstrap()
                .group(_acceptGroup, _socketGroup)
                .channel(NioServerSocketChannel.class)
                .childOption(ChannelOption.TCP_NODELAY, true)
                .childOption(ChannelOption.SO_KEEPALIVE, true)
                .childHandler(new ChannelInitializer<Channel>()
                {
                    @Override
                    protected void initChannel(Channel ch) throws Exception
                    {
                        String session = sessionPrefix + SESSION_ENCODING.encode(Longs.toByteArray(sessionCounter.next()));

                        ChannelPipeline pipeline = ch.pipeline();
                        pipeline.addLast("session", new SessionHandler(session));
                        if (_expectProxyProtocol) {
                            pipeline.addLast("haproxy", new HAProxyMessageDecoder());
                        }
                        pipeline.addLast("tracker", _connectionTracker);
                        pipeline.addLast("handshake", new XrootdHandshakeHandler(XrootdProtocol.LOAD_BALANCER));
                        pipeline.addLast("encoder", new XrootdEncoder());
                        pipeline.addLast("decoder", new XrootdDecoder());
                        if (_log.isDebugEnabled()) {
                            pipeline.addLast("logger", new LoggingHandler(NettyXrootdServer.class));
                        }
// INJECT THE CREDENTIAL CLIENT IF THE PLUGIN PROTOCOL MATCHES GSI:
                        for (ChannelHandlerFactory factory: _channelHandlerFactories) {
                            pipeline.addLast("plugin:" + factory.getName(), factory.createHandler());
                        }
                        pipeline.addLast("redirector", new XrootdRedirectHandler(_door, _rootPath, _requestExecutor, _queryConfig, _appIoQueues));
                    }
                });
```

The strategy which seems to make most sense is a greedy + fail later one.  That is, when the GSI authentication handler is called to authenticated the client, and it is successful, it automatically tries to get the proxy from the service as well.  That is because it is too early here to know whether the login is for TPC or not.  If the proxy does not exist, the third-party attempt will fail downstream with an appropriate exception.

The webdav call looks like this:

```
return _credentialService.getDelegatedCredential(
                    dn, Objects.toString(Subjects.getPrimaryFqan(subject), null),
                    20, MINUTES);
```

For the GSIAuthenticationHandler (xrootd4j), which implements the AuthenticationProvider SPI and is what is loaded above, the Subject is not present.  This step will have to occur when the client actually passes its public key cert during the handshake.  The relevant info will have to be extracted from the key chain, much as the XACML module does, in order for the parameters to be filled in (DN, primary Fqan).

In order to make the proxy available, however, it needs to bubble back up to the calling layer.  This will probably involve a map <Subject, Object> of proxies, held by the server and similarly injected into both the `GSIAuthenticationHandler` and the `XrootdRedirectHandler`, the first registering the proxy and the second accessing it.  We may be able to optimize here by a GuavaCache from which the proxies are evicted every so often.

The process of passing the proxy along to the pool occurs during the doOnOpen of the `XrootdRedirectHandler`.  When TPC to dCache is involved, the code path involves a write transfer to the pool:

```
                transfer = _door.write(remoteAddress, path,
                        ioQueue, uuid, createDir, overwrite, size, _maximumUploadSize,
                        localAddress, req.getSubject(), _authz, persistOnSuccessfulClose,
                        ((_isLoggedIn) ? _userRootPath : _rootPath));
```

Under the covers, in the XrootdDoor, this generates a transfer, but also messages with the selected pool to start a mover on its behalf:

```
transfer.selectPoolAndStartMover()
```

The `Transfer` in turn eventually calls `startMoverAsync`, which creates and embeds the `ProtocolInfo` object.

```
ProtocolInfo protocolInfo = getProtocolInfoForPool();
        PoolIoFileMessage message;
        if (isWrite()) {
            long allocated = _allocated;
            if (allocated == 0 && fileAttributes.isDefined(SIZE)) {
                allocated = fileAttributes.getSize();
            }
            message =
                    new PoolAcceptFileMessage(pool.getName(), protocolInfo, fileAttributes, pool.getAssumption(), _maximumSize, allocated);
        } 
```

We can thus have the `XrootdRedirectHandler` also pass the proxy into the door's `Transfer` creation method, and then have the Transfer itself place it in the `ProtocolInfo` implementation (`XrootdProtocolInfo`) to be included in the `PoolAcceptFileMessage` message.

On the other side of the message communication, the `XrootdPoolRequestHandler`'s `doOnOpen` method can easily pull out the proxy from the protocol info when the write is TPC:

```
                } else if ((msg.isNew() || msg.isReadWrite()) && isWrite) {
                        boolean posc = (msg.getOptions() & kXR_posc) == kXR_posc ||
                                        file.getProtocolInfo().getFlags()  <<<<<<<<<<<<<<<<<<<<<<<<< 
                                            .contains(XrootdProtocolInfo.Flags.POSC);
                        if (opaqueMap.containsKey("tpc.src")) {
                            _log.trace("Request to open {} is as third-party destination.", msg);
                            descriptor = new TpcWriteDescriptor(file, posc, ctx,
                                                                _server,
                                                                opaqueMap.get("org.dcache.xrootd.client"),
                                                                new XrootdTpcInfo(opaqueMap));
                    } else {
                        descriptor = new WriteDescriptor(file, posc);
                    }
                }
```

The proxy would be included in the constructor for the `TpcWriteDescriptor`, which would then use it to construct the `XrootdTpcClient`.

The final step would then simply allow access to it directly by the `GSIClientAuthenticationHandler` (or any other handler, if the code is to be generic), into which the client is already injected, rather than having the proxy be constructed by the `GSIClientAuthenticationFactory` as it currently is; the pipeline is built in the `XrootdTpcClient`:

```
 private void injectHandlers(ChannelPipeline pipeline,
                                List<ChannelHandlerFactory> plugins,
                                TpcSourceReadHandler readHandler)
    {
        pipeline.addLast("decoder", new XrootdClientDecoder(this));
        pipeline.addLast("encoder", new XrootdClientEncoder(this));
        AbstractClientRequestHandler handler = new TpcClientConnectHandler();
        handler.setClient(this);
        pipeline.addLast(handler);
        for (ChannelHandlerFactory factory : plugins) {
            ChannelHandler authHandler = factory.createHandler();
            if (authHandler instanceof AbstractClientRequestHandler) {
                ((AbstractClientRequestHandler)authHandler).setClient(this); <<<<<<<<
            }
            pipeline.addLast(authHandler);
        }
        readHandler.setClient(this);
        pipeline.addLast(readHandler);
    }
```

## DIAGRAM OF INTERACTIONS
![](https://raw.githubusercontent.com/alrossi/dcache-miscellany/master/xrd-delegation.png)


### A POSSIBLE ALTERNATIVE

Another option is just to put the credential client directly in the `XrootdDoor` class, and on transfer creation use the `Subject` to try to get the proxy, and pass it directly into the transfer as before.   That would save the caching mechanism.  

This would mean that the XrootdTPCClient might well be made to hold an Object, and that the `GSIClientAuthenticationHandler` will just fail if that proxy is of the wrong type.  

I avoided that solution because the whole proxy mechanism (in this context at least) seems to be specific to  GSI.  But this alternative certainly would comport fewer changes. 