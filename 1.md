I called weather api from the code.

I used sttp client.

I import the library.

```
libraryDependencies += "com.softwaremill.sttp.client3" %% "core" % "3.0.0-RC13"
```

Then I write code in a single file.

```
import sttp.client3._

object callWeather extends App {
  val parameters = Map("lat" -> "13.745890", "lon" -> "100.538807", "exclude" -> "daily,minute", "appid" -> "739c8ef7068e5b553b1e08219ce008d4")
  val myRequest = basicRequest
    .get(uri"https://api.openweathermap.org/data/2.5/onecall?$parameters")
  val backend = HttpURLConnectionBackend()
  val response = myRequest.send(backend)
  println(response.body)
}
```

There are 3 important elements for sttp to work.

First is the request. I created request from **basicRequest** then I describe the request to use GET method with specified uri.

One trick I learn here is that when I create uri I can parse Map variable in to translate to query parameters. As I declare parameters variable above then it is automatically become understandable url by uri method.

The next important element is the backend. It can be used with various type of backend. I don't know much about this. But backend is the one who do the actual work of the internet magic.

The last thing is the response. We get this by call request.send method then pass in the backend.