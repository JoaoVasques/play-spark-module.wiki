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
#### GetContextsConfig
#### DeleteContext
#### StopContext


# Job API