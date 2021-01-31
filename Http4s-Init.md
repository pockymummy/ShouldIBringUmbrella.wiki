I wanted to learn HTTP server for Scala. 

The first thing I tried is http4s.

I followed the tutorial from [documentation](https://http4s.org/v0.21/).

I copied command `sbt -sbt-version 1.3.12 new http4s/http4s.g8 -b 0.21` to the terminal and run it.

Then kept pressing enter until the process is finished.

If you just press enter for the previous step, then your should have folder name **quickstart**.

To run the project `cd quickstart` and do `sbt run`

Wait until the server is run and you see this line`[ioapp-compute-0] INFO  o.h.b.c.n.NIO1SocketServerGroup - Service bound to address /0:0:0:0:0:0:0:0:8080 
`

You can try the functionality of your project by go to browser and try put this in url box `http://localhost:8080/joke` then press enter. You can press enter again and again to see the different result.

Another thing you can try is this url `http://localhost:8080/hello/me`. When you see the result try change **me** in the url to find more wonder.

I speculated the magic for these tricks lie within **QuickStartsRoutes.scala**. There are specifications Url path and what action should be done to serve respond back.

I try added in my own routes.

```
 def testRoutes[F[_]: Sync](): HttpRoutes[F] = {
    val dsl = new Http4sDsl[F] {}
    import dsl._
    HttpRoutes.of[F] {
      case GET -> Root / "test" =>
      Ok("This is my test routes")
    }
  }
```

Then I add my own routes to the App in **QuickstartServer.scala**
```
 httpApp = (
        QuickstartRoutes.helloWorldRoutes[F](helloWorldAlg) <+>
        QuickstartRoutes.jokeRoutes[F](jokeAlg) <+>
          QuickstartRoutes.testRoutes[F]()
      ).orNotFound
```
After rerun the set run, I can enter `http://localhost:8080/test` in the browser to get my own defined result.
