# Log(\_:log:type:file:function:line:)

Wrapper for  os\_log logging system. It currently shows filename,  function, and line number,
but that might be removed if it shows any negative performance impact (Apple recommends against it).

``` swift
@inline(__always)
public func Log(_ items: Any?...,
                log: OSLog = OSLog.general,
                type: OSLogType = .info,
                file: String = #file,
                function: String = #function,
                line: Int = #line) 
```

Parameters:
\- items:  Output message or variable list of objects
\- log: One of the log types from the Log struct, defaults to .general
\- type: OSLogType, defaults to .info
\- file:  Filename from the log message, should  not be set explicitly
\- function: Function enclosing the log message, should not be set explicitly
\- line: Line number of the log method, should  not be set explicitly
