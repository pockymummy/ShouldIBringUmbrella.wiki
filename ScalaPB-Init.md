I try ScalaPb to create Grpc server.

First update the **build.sbt**

```scala
PB.targets in Compile := Seq(
  scalapb.gen() -> (sourceManaged in Compile).value / "scalapb"
)


libraryDependencies ++= Seq(
  "com.thesamet.scalapb" %% "scalapb-runtime" % scalapb.compiler.Version.scalapbVersion % "protobuf",
  "com.thesamet.scalapb" %% "scalapb-runtime-grpc" % scalapb.compiler.Version.scalapbVersion,
  "io.grpc" % "grpc-netty" % scalapb.compiler.Version.grpcJavaVersion
)
```

Then update **project/plugins.sbt**

```
addSbtPlugin("com.thesamet" % "sbt-protoc" % "1.0.0-RC4")

libraryDependencies += "com.thesamet.scalapb" %% "compilerplugin" % "0.10.9"
```

Next, create protobuf message and service. Create .proto file in **src/main/protobuf** so that compiler can pickup and generate the protobuf object. I created **src/main/protobuf/hello.proto**

```
syntax = "proto3";

package example;

service Greeter {
  rpc SayHello(HelloRequest) returns (HelloReply) {}
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

When run sbt compile, the generated protobuf object is in **target/scala2.13/src_managed/main**.

My Grpc service is Greeter and the compiler generated GreeterGrpc for me. I need to implement the business logic for my service by create a class that extend the Greeter trait as defined in generated object.

I created Greeting Service at **src/main/scala/helloWorld/GreetingService.scala**

```
package helloWorld

import example.hello.{GreeterGrpc, HelloReply, HelloRequest}

import scala.concurrent.Future

class GreetingService extends GreeterGrpc.Greeter {
  override def sayHello(request: HelloRequest): Future[HelloReply] = {
    val reply = HelloReply(message = "Hello " + request.name)
    Future.successful(reply)
  }
}
```

And then I create server at **src/main/scala/helloWorld/HelloWorldServer.scala**

```
package helloWorld

import java.util.logging.Logger

import example.hello.{GreeterGrpc, HelloReply, HelloRequest}
import io.grpc.{Server, ServerBuilder}
import helloWorld.GreetingService

import scala.concurrent.{ExecutionContext, Future}

object HelloWorldServer extends App {
    val server = new HelloWorldServer(ExecutionContext.global)
    server.start()
    server.blockUntilShutdown()
}

class HelloWorldServer(ec: ExecutionContext) { self =>

  private[this] var server: Server = null

  private def start(): Unit = {
    server = ServerBuilder.forPort(8090)
      .addService(GreeterGrpc.bindService(new GreetingService, ec))
      .build()
      .start()
  }

  private def blockUntilShutdown(): Unit =
    if (server != null) {
      server.awaitTermination()
    }
}
```

Useful sources:
[https://scalapb.github.io/docs/installation](https://scalapb.github.io/docs/installation)
[https://scalapb.github.io/docs/grpc](https://scalapb.github.io/docs/grpc)
[http://www.beyondthelines.net/computing/grpc-in-scala/](http://www.beyondthelines.net/computing/grpc-in-scala/)