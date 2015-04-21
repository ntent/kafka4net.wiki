## Logger
Kafka4net supports 2 most popular loggers log4net and NLog. Just call 

    kafka4net.Logger.SetupLog4Net()

or

    kafka4net.Logger.SetupNLog()
and kafka4net will start logging into host application configured logger.

## Tracing
Kafka4net supports ETW tracing. If you do not have preferred tracing viewer, I would recommend PerfView. It does not have pretty UI but does its job very well and saved me countless hours of debugging.

TODO: PrefView screenshots

## Counters
TODO: think how to expose important events, such as buffers fill ratio and expose them via Metric.Net