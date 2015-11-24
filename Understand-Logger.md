Logger in any application is one of the strongest, yet simple tools for user to monitor application behavior.
Saturn72 log mechanism was designed to enable maximum flexibility over abstraction.

There are 2 main Components in the log hierarchy:
`ILogger` (`Saturn72.Core.Logging` namespace) this is single instance (by utilizing `Autofac` life-cycle management). This object is the object to resolve when logging is required. 
`ILogger` implementation, `Logger` creates `LogRecord` entity from the given data sent to and uses its `ILogWriter` member to perform the actual insertion of the `LogRecord`.
Another important object is `LogRecord`. this object represents record in log and behaves as contract for data needed to be written to log

Fortunately `Saturn72` enables the following log behavior
- Override `ILogWriter` to change log container (text file, database, memory etc.)
- Override `ILogger` behavior to introduce difference function flow when `InsertLogRecord` method is called
- Write the same message to multiple loggers

Object override is done by creating new implementation of the desired interface and registration in the relevant `IDependencyRegistrar` (which is used by `Autofac` to register objects dependencies - see (Understand Dependency Injection)[Understand Dependency Injection]). After your override is registered use the next code principle to add log record:
        
    //when override the default ILogger
    var myLoggerImpl = EngineContext.Current.Resolve<ILogger>();
    myLoggerImpl.InsertLogRecord(...)
    
    //When registered by key
    var key = _<your_key_value>_
    var myKeyedLoggerImpl = EngineContext.Current.Resolve<ILogger>(key);
    myKeyedLoggerImpl.InsertLogRecord(...)
    
Another option is to hold multiple `ILogger` implementation in your application and request to insert new log record to all simultaneously. `InsertLogRecord` extension method resides in `LoggerExtensions.cs` would do this work for you:

    //first resolve all loggers instances
    var logger1 = EngineContext.Current.Resolve<ILogger>(key1);
    var logger2 = EngineContext.Current.Resolve<ILogger>(key2);
    //next - create collection 
    var loggerCollection = new ILogger{ logger1, logger2};
    //finally - insert log records
    loggerCollection.InsertLog(l=>l.InsertLogRecord(...));


The third aspect of the log mechanism is `ILogService` (implemented by `LogService` and resides in `Saturn72.Core.Services.Logging`). This is service to consume log data source log records. the default implementation is aimed to `SqlServer` log record container and is utilized in log presentation layer of `Saturn72.Web` project