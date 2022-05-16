Release Notes 1.7.1

* `slf4j.osgi` is updated to work with later versions of the OSGi Log Service specification. `slf4j.osgi` now uses a Proxy to "implement" the OSGi Log Service `Logger` type if stub logging is necessary during early system initialization. So now `slf4j.osgi` imports the `org.osgi.service.log` package at the wider consumer range of `[1.4,2)`.
