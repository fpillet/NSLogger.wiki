# NSLogger API
This page documents the client side NSLogger API you can use in your application

## Logger initialization
    Logger* LoggerInit();
Initializes a new logger. You only need to do this once, unless you need multiple separate loggers. The first initialized logger becomes the default logger (you can change this by using `LoggerSetDefaultLogger()`)


    void LoggerStart(Logger *logger);
Start the logging thread. From this point on, you can start using logging calls.


    void LoggerStop(Logger *logger);
Stop logging and disconnect from desktop viewer, if connected. This also stops the logging thread, and frees the `Logger*` structure. When using only one logger (the common case), you don't really need to stop the logger before the application exits.


## Logger configuration
    void LoggerSetOptions(Logger *logger, BOOL logToConsole, BOOL bufferLocallyUntilConnection, BOOL browseBonjour, BOOL browseOnlyLocalDomains);
Change options for a logger:

 * **logToConsole** currently redirects traces to console (like *NSLog()*) instead of sending them over the wire. **Warning** the meaning of this option will change soon, allowing dual output of traces both to console and to the desktop viewer. This option is initially set to ***NO**.
 * **bufferLocallyUntilConnection** determines whether the Logger stores traces in memory until a viewer connection is acquired. Initially set to **YES**.
 * **browseBonjour** enables or disables Bonjour browsing to find the desktop viewer. Since direct connections to a URL / IP address are not implemented yet, you should always set this option to **YES** (the default)
 * **browseOnlyLocalDomains** is a Bonjour browsing option that determines whether NSLogger should only look for loggers on the device's local Bonjour domain (*local.*) or look into all domains (i.e. MobileMe, etc). Default value is **YES**.
#####

    void LoggerSetDefaultLogger(Logger *aLogger);
Change the default logger, which is by default the first initialized logger.

    Logger* LoggerGetDefaultLogger(Logger *aLogger);
Retrieve the default logger. If you only use one logger (the common case, it is convenient to not store the Logger instance returned by *LoggerStart()*, but instead at close time to call: `LoggerStop(LoggerGetDefaultLogger());`

## Logging calls that use the default Logger
