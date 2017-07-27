MeTL servers have an endpoint for importing data from authenticated sources.

## Prerequisites

Check target MeTL server config:

    <liftConfiguration>
      <maxMimeSize>1048576000</maxMimeSize>
      <maxMimeFileSize>524288000</maxMimeFileSize>
      <bufferUploadsOnDisk>true</bufferUploadsOnDisk>
    </liftConfiguration>

Check jetty settings in startup script (/srv/init.d/jetty):

    -Dorg.eclipse.jetty.server.Request.maxFormContentSize=300000000