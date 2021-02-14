You can keep multiple subproject in a single build.

A project is defined by declaring a lazy val of type Project.

```
lazy val util = (project in file("util"))

lazy val core = (project in file("core"))
```

The name of val is used as subProject Id.

There are two ways to set common settings to all subProject. 

First is `ThisBuild`.

```
ThisBuild / organization := "com.example"
ThisBuild / version      := "0.1.0-SNAPSHOT"
ThisBuild / scalaVersion := "2.12.13"

lazy val core = (project in file("core"))
  .settings(
    // other settings
  )

lazy val util = (project in file("util"))
  .settings(
    // other settings
  )
```

Second is to create Seq of settings and apply it to `settings` call of each project.

```
lazy val commonSettings = Seq(
  scalaVersion := "2.13.4"
)

lazy val shouldIBringUmbrella = project
  .in(file("."))
  .settings(
    name := "ShouldIBringUmbrella",
    commonSettings
  )

lazy val common = project
  .in(file("common"))
  .settings(
    name := "common",
    commonSettings
  )
```

Among subproject they may have dependency with each others. There are two types of dependency: aggregate and classpath.

Aggregation mean running a task on aggregate project will broadcast to aggregated project. Ex. running compile on root will also compile aggregated subProject.

```
lazy val root = (project in file("."))
  .aggregate(util, core)

lazy val util = (project in file("util"))

lazy val core = (project in file("core"))
```

A project may depend on other project and required other project on the classpath. This is done by `dependsOn`.

```
lazy val core = project.dependsOn(util)
```




