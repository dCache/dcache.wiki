We begin by noting the following:

1. using the `PEMCredential` currently generated from the host certificate has the disadvantage that all pool DNs must be distributed to all the grid-mapfiles used by all the SLAC servers we would transfer files from into dCache.  
1. SLAC is working on delegation from the `xrdcp` client, which presumably would pass the credential in some form in the request; hence extraction will probably be done on the door, because after redirect to the pool, the xrdcp client will not be using GSI.
1. this means that in order to facilitate the change from an intermediate solution (using the delegation service) to using the proxy given us by `xrdcp`, it makes most sense to implement the extraction in the door, and pass the credential in serialized form via message (or as part of a serialized object contained in the message) to the pool's mover.  A good candidate for this is the `ProtocolInfo` object, which is constructed by the `Transfer` and given to the pool mover via a message.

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
