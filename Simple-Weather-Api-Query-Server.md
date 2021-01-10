I created simple weather Api Query Server.

This server receive Grpc called with no parameter, then it query weather Api with pre-defined parameter, and return the response back as Grpc response.

We will wrap the functionality to call the WeatherApi in the **SimpleWeatherApiQueryService.scala**. I defined the trait which describe query function then implement the trait.

```
package example.simpleWeatherQueryServer

import sttp.client3.{HttpURLConnectionBackend, UriContext, basicRequest}

trait SimpleWeatherApiQueryService {
  def queryWeather(): String
}

class SimpleWeatherApiQueryServiceImpl extends SimpleWeatherApiQueryService {
  override def queryWeather(): String = {
      val parameters = Map("lat" -> "13.745890", "lon" -> "100.538807", "exclude" -> "daily,minute", "appid" -> "739c8ef7068e5b553b1e08219ce008d4")
      val myRequest = basicRequest
        .get(uri"https://api.openweathermap.org/data/2.5/onecall?$parameters")
      val backend = HttpURLConnectionBackend()
      val response = myRequest.send(backend)
      response.body.getOrElse("error")
  }

```

We can other implementation of the service that query the Weather Api. It just need to extend the trait. 

In the server part, we will use the same proto file from HellWorld Grpc tutorial. I created the **SimpleWeatherQueryService.scala** which extend from Greeter trait.

```
package example.simpleWeatherQueryServer

import example.hello.GreeterGrpc.Greeter
import example.hello.{HelloReply, HelloRequest}

import scala.concurrent.Future

class SimpleWeatherQueryService(simpleWeatherApiQueryService: SimpleWeatherApiQueryService) extends Greeter{
  override def sayHello(request: HelloRequest): Future[HelloReply] = {
    val reply = HelloReply(simpleWeatherApiQueryService.queryWeather())
    Future.successful(reply)
  }
}
```

We inject WeatherApiQueryService trait into the Grpc service so the implementation can always be changed.

Next we use the service in the Grpc server.

```
package example.simpleWeatherQueryServer

import example.hello.GreeterGrpc
import io.grpc.{Server, ServerBuilder}

import scala.concurrent.ExecutionContext

object SimpleWeatherQueryServer extends App {
  val server = new SimpleWeatherQueryServer(ExecutionContext.global)
  server.start()
  server.blockUntilShutdown()
}

class SimpleWeatherQueryServer(ec: ExecutionContext) {self =>

  private[this] var server: Server = null

  private def start(): Unit = {
    val simpleWeatherApiQueryService = new SimpleWeatherApiQueryServiceImpl
    server = ServerBuilder.forPort(8090)
      .addService(GreeterGrpc.bindService(new SimpleWeatherQueryService(simpleWeatherApiQueryService), ec))
      .build()
      .start()
  }

  private def blockUntilShutdown(): Unit =
    if (server != null) {
      server.awaitTermination()
    }

}
```
