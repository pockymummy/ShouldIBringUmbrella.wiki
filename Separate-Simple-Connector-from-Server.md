I created an incomplete ServerApp. It lack the server part because I am not sure yet how to nicely package server implementation.
```
package infrastructure

import simpleWeatherQueryConnector.service.common.SimpleInitializationService
import weatherQuery.WeatherQueryServer.WeatherQueryServerGrpc

import scala.concurrent.ExecutionContext

object ServerApp extends App {
  implicit val ec: ExecutionContext = ExecutionContext.global

  val simpleService = SimpleInitializationService.load()
  val grpcService = WeatherQueryServerGrpc.bindService(new WeatherQueryServerImpl(simpleService), ec)
}
```

You can see that **simpleService** is derived from **SimpleInitializationService.load()**. On the other hand, **grpcService** is derived from **WeatherQueryServerGrpc.bindService(new WeatherQueryServerImpl(simpleService), ec)**.