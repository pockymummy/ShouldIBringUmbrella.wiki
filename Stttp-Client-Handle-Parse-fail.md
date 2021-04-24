I handle error in case of parsing fail

First I specify sttpClient to response as type (raw, parsed)

```
val myRequest = basicRequest
      .get(uri"https://api.openweathermap.org/data/2.5/onecall?$parameters")
      .response(asBoth(asJson[OpenWeatherOneCallResponse], asStringAlways))
```

Then I can log raw response, for investigation
```
 val response = myRequest.send(backend)
    val (parsed, raw) = response.body
    LoggingService.info(s"SeriousHttpService: SeriousQuery Raw Response ${raw}")
```

The parsed response return an Either so I use handle it when parsed fail to return Future Fail
```
    parsed match {
      case Right(value) => Future.successful(value)
      case Left(e) => Future.failed(e)
    }
```