In `build.sbt` file we can have build definitions. It consist of set of projects which is literally of Scala type Project. The term project here can be ambiguous so subproject is used instead.

```
lazy val shouldIBringUmbrella = project
  .in(file("."))
  .settings(
    name := "ShouldIBringUmbrella",
    scalaVersion := "2.13.4"
  )
```

The subproject is configured by key-value pairs. The key name is configured to "ShouldIBringUmbrella".

There are three types of Keys.
1) SettingKey
2) TaskKey
3) InputKey

In Sbt Shell, you can type task key to execute a task. `compile` is also a key that is why when we type it will compile code. If you type the name of Setting Key the value will be shown. You can learn more by type `inspect <key name>`. 