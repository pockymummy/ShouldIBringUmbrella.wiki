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

**simpleService** is a separated layer of connector to the Weather Api. It is a class that implement the trait of Grpc protobuf.

I created 3 protobuf files. Two are request and response. One is the server service.
```
syntax = "proto3";

package weatherQuery;

message WeatherQueryRequest {
  string request = 1;
}
```
```
syntax = "proto3";

package weatherQuery;

message WeatherQueryResponse {
  string response = 1;
}
```
```
syntax = "proto3";

package weatherQuery;

import "WeatherQueryRequest.proto";
import "WeatherQueryResponse.proto";

service WeatherQueryServer {
  rpc queryWeather(weatherQuery.WeatherQueryRequest) returns (weatherQuery.WeatherQueryResponse) {}
}
```

I created a **common** package. Inside I create **WeatherQueryService.scala** this is a template class that will receive implemented service and use in Grpc server. Noted that this class may not need to couple with Grpc as I can change its super class. The initialisation of connector will generate this class.

Another thing in **common** package is the query service. This is the service available in our server. Connectors will have to implement this logic.

Then I create a **simpleQueryConnector** package. This package represent the implementation of simple version connector. I need the **initializationService** file, it will generate the implemented server file.
```
package simpleWeatherQueryConnector.service.common

import common.WeatherQueryService
import simpleWeatherQueryConnector.service.query.SimpleQueryService

import scala.concurrent.ExecutionContext

object SimpleInitializationService {
  def load()(implicit ec: ExecutionContext): WeatherQueryService = {
    val simpleHttpService = new SimpleHttpServiceImpl()
    val simpleQueryService = new SimpleQueryService(simpleHttpService)
    new WeatherQueryService(simpleQueryService)
  }
}
```
I created the **service** package and implement the QueryService. Over here we need the implementation of http layer. So I created the **http** package and define the trait and implementation of http layer. I plug in the http implementation to the query service.

To put in summary the ServerApp don't have real implementation. The common define the trait for the implementation. In the connector the logic of http layer and the client and how to call reside within. The connector layer must implement the trait of the common and has initialisation service that return the implemented server.