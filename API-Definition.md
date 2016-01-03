There are two types of API categories: context and job.

In each API, you always need to provide an implicit *Timeout*

# Context API

The Context API is responsible for starting and managing Spark Contexts and has the following methods:

#### SaveSparkContext

```scala
@implicitNotFound(msg = "Cannot find implicit timeout") 
  def saveSparkContext(conf: SparkConf)(implicit timeout: Timeout): Future[Try[String]]
```

This method saves a Spark Configuration on Play-Spark Module persistence actor and returns the context's application id. 

If no Configuration exists, it calls *StartContext* to initialise a Spark Context.

Example:

```scala
val api: PlaySparkApi = //injected via Guice
val conf = new SparkConf()
             .setMaster("local[2]")
             .setAppName("Play-Spark-Module-Demo")

implicit val timeout = Timeout(5 seconds)

api.saveSparkContext(conf).onComplete {
   case Success(appId) => ...
   case Failure(ex) => ...
}

```

#### StartContext

```scala
@implicitNotFound(msg = "Cannot find implicit timeout") 
  def startContext(contextId: String)(implicit timeout: Timeout): Future[Try[Unit]]
```

This method starts a Spark Context using the configurations' id that was returned from *saveSparkContext*. Since you cannot run two Spark Contexts on the same JVM. Each call to *startContext* stops the current context and initialises a new one. 

Example:

```scala
val api: PlaySparkApi = //injected via Guice
val contextId = ... //returned from saveSparkContext

implicit val timeout = Timeout(5 seconds)

api.startContext(contextId).onComplete {
   case Success() => ...
   case Failure(ex) => ...
}

```

#### GetContextsConfig

```scala
 @implicitNotFound(msg = "Cannot find implicit timeout")
  def getContextsConfig()(implicit timeout: Timeout): Future[List[SparkConf]]
```

This method returns a list containing all spark configurations.

Example:

```scala
val api: PlaySparkApi = //injected via Guice
val contextId = ... //returned from saveSparkContext

implicit val timeout = Timeout(5 seconds)

api.getContextsConfig().onComplete {
   case Success(config) => ...
   case Failure(ex) => ...
}

```

#### DeleteContext

```scala
@implicitNotFound(msg = "Cannot find implicit timeout") 
 def deleteContext(contextId: String)(implicit timeout: Timeout): Future[Try[Unit]]
```

This method deletes a spark context from Play-Spark module persistence actor. It also stops it if it's currently running.

Example:

```scala
val api: PlaySparkApi = //injected via Guice
val contextId = ... //returned from saveSparkContext

implicit val timeout = Timeout(5 seconds)

api.deleteContext(contextId).onComplete {
   case Success() => ...
   case Failure(ex) => ...
}

```

#### StopContext

```scala
@implicitNotFound(msg = "Cannot find implicit timeout") 
  def stopContext()(implicit timeout: Timeout): Future[Try[Unit]]
```

This method stops the spark context that is currently running.

Example:

```scala
val api: PlaySparkApi = //injected via Guice
val contextId = ... //returned from saveSparkContext

implicit val timeout = Timeout(5 seconds)

api.stopContext().onComplete {
   case Success() => ...
   case Failure(ex) => ...
}

```

# Job API

#### StartJob

```scala
  @implicitNotFound(msg = "Cannot find implicit timeout")
  def startJob(job: SparkJob, contextId: String)(implicit timeout: Timeout): Future[SparkJobResult]
```

Starts an asynchronous job with the specified timeout. Do to the nature of the job you might want to pass the timeout curried. The job passed as argument must extend the trait `SparkJob`

Example:

```scala

private class LongPiJob extends SparkJob {
  private val rand = new Random(now)

  override def runJob(sc: SparkContext): Any = {
     ...
  }
  .....
}

....
val api: PlaySparkApi = //injected via Guice

val timeout = Timeout(60 seconds)
val job = new LongPiJob()
val futureResult: Future[SparkJobResult] = api.startJob(job, "contextId")(timeout)

```

#### StartSyncJob

```scala
  @implicitNotFound(msg = "Cannot find implicit timeout duration")
  def startSyncJob(job: SparkJob, contextId: String)(implicit timeout: Timeout): SparkJobResult
```

Starts a synchronous job with the specified timeout.

Example:

```scala

private class LongPiJob extends SparkJob {
  private val rand = new Random(now)

  override def runJob(sc: SparkContext): Any = {
     ...
  }
  .....
}

....
val api: PlaySparkApi = //injected via Guice

val timeout = Timeout(60 seconds)
val job = new LongPiJob()
val futureResult: Future[SparkJobResult] = api.startSyncJob(job, "contextId")(timeout)

```