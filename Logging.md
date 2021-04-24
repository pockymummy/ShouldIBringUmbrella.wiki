I use Scala-Logging

https://github.com/lightbend/scala-logging

The library is a wrapper of SLF4J

Import library

```
libraryDependencies += "com.typesafe.scala-logging" %% "scala-logging" % "3.9.3"
```

Import compatible backend

```
libraryDependencies += "ch.qos.logback" % "logback-classic" % "1.2.3"
```


Lazy Logging
```
Class MyClass extends LazyLogging {
  logger.debug("This is very convenient ;-)")
}
```