# Archiving into WebCenter Content
## Transactions show ARC0400400036 error in Dashboard
Error message in Archiver.log (ODEE_HOME/documaker/docfactory/temp/archive/logs/Archiver.log)
```
[BatchProcessor.java:325]-oracle.documaker.archiver.BatchProcessor.run:  Archive Destination WebCenterContent not defined in Connector oracl
e.documaker.ecmconnector.connectorapi.exceptions.SourceException: postImportAllDocument(): Error getting Document URL - Failed executing DocInfoByNameRequest request - java.lang.NullPoin
terException
        at oracle.documaker.ecmconnector.connectorapi.Source.importDocuments(Source.java:254)
        at oracle.documaker.archiver.BatchProcessor.run(BatchProcessor.java:294)
        at oracle.documaker.archiver.Archiver.processTicket(Archiver.java:358)
        at oracle.documaker.archiver.Archiver.run(Archiver.java:307)
Caused by: oracle.documaker.ecmconnector.connectorapi.exceptions.PhaseException: postImportAllDocument(): Error getting Document URL - Failed executing DocInfoByNameRequest request - jav
a.lang.NullPointerException
        at oracle.documaker.ecmconnector.ucmdestination.UCMDestination.postImportAllDocument(UCMDestination.java:454)
        at oracle.documaker.ecmconnector.connectorapi.Destination.internalPostImportAllDocuments(Destination.java:269)
        at oracle.documaker.ecmconnector.connectorapi.Source.importDocuments(Source.java:241)
        ... 3 more
Caused by: oracle.documaker.ezridc.exceptions.EzRIDCException: Failed executing DocInfoByNameRequest request - java.lang.NullPointerException
        at oracle.documaker.ezridc.Request.executeRequest(Request.java:101)
        at oracle.documaker.ecmconnector.ucmdestination.UCMDestination.postImportAllDocument(UCMDestination.java:355)
        ... 5 more
```
* Affected Version(s): ODEE 12.6.3, 12.6.2, 12.5.x, 12.4.x, possibly older versions.
* Resolution: add or set the following property in `DESTINATION - WebCenterContent - Configuration`:
```
UCM.retry.count=0
```
* Reason: Archiver attempts to get a link to the document after ingestion into WebCenter Content, however the processing through Inbound Refinery may not be immediately available. This setting will cause the Archiver to **not** attempt to get the link to the document. This means the link to the archived version of the document will not be available through Documaker Dashboard or DWS requests for doGetPublishingInfo, however the document will still be available (until purged from processing or historical tables). This does not affect the archiving of the document into WebCenter Content.
## Transactions show 541 Archiver Error in Dashboard
Note that there are multiple possibilities for this generic error. Read on for further guidance.
### Archiver Log shows NoClassDefFoundError: org/apache/commons/httpclient/HttpConnectionManager
Error message in Archiver.log (ODEE_HOME/documaker/docfactory/temp/archive/logs/Archiver.log)
```
[Archiver.java:234]-oracle.documaker.archiver.Archiver.initConnector:  Connector failed to initialize oracle.documaker.ecmconnector.connectorapi.exceptions.FrameworkInitializationException: Required constructor execution failed - oracle.documaker.ecmconnector.ucmdestination.UCMDestination - java.lang.NoClassDefFoundError: org/apache/commons/httpclient/HttpConnectionManager
        at oracle.documaker.ecmconnector.connectorapi.frameworks.DestinationFramework.initialize(DestinationFramework.java:261)
        at oracle.documaker.ecmconnector.connectorapi.frameworks.ConnectorFramework.initialize(ConnectorFramework.java:113)
        at oracle.documaker.archiver.Archiver.initConnector(Archiver.java:228)
        at oracle.documaker.archiver.Archiver.configure(Archiver.java:173)
        at oracle.documaker.process.util.ProcessHelper.getWorker(ProcessHelper.java:77)
        at oracle.documaker.process.ProcessShell.start(ProcessShell.java:958)
        at oracle.documaker.process.ProcessShell.main(ProcessShell.java:683)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at oracle.documaker.process.Startup.main(Startup.java:211)
Caused by: java.lang.reflect.InvocationTargetException
        at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
        at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
        at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
        at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
        at oracle.documaker.ecmconnector.connectorapi.frameworks.DestinationFramework.initialize(DestinationFramework.java:200)
        ... 11 more
Caused by: java.lang.NoClassDefFoundError: org/apache/commons/httpclient/HttpConnectionManager
        at oracle.stellent.ridc.common.http.utils.RIDCHttpClientUtils.createHttpClient(RIDCHttpClientUtils.java:45)
        at oracle.stellent.ridc.protocol.http.IdcHttpConnectionManager.createConnection(IdcHttpConnectionManager.java:48)
        at oracle.stellent.ridc.protocol.http.IdcHttpConnectionManager.createConnection(IdcHttpConnectionManager.java:30)
        at oracle.stellent.ridc.protocol.impl.SimpleConnectionPool.acquireConnection(SimpleConnectionPool.java:43)
        at oracle.stellent.ridc.IdcClient.sendRequest(IdcClient.java:151)
        at oracle.documaker.ezridc.Request.executeRequest(Request.java:77)
        at oracle.documaker.ecmconnector.ucmdestination.UCMDestination.populateColumnList(UCMDestination.java:492)
        at oracle.documaker.ecmconnector.ucmdestination.UCMDestination.<init>(UCMDestination.java:126)
```
* Affected Version(s): ODEE 12.6.3, 12.6.2, 12.5.x, 12.4.x, possibly older versions.
* Resolution: set the following properties in DESTINATION - WebCenterContent - Configuration. Replace `content_server_host` and `idc_port` with appropriate settings for your environment.
```
destination.ucm.connectionstring_0=idc://content_server_host:idc_port
```
* Reason: installer default value uses HTTP protocol for connection string, however IDC protocol is required.