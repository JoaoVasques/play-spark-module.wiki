To integrate Play-Spark Module in your Play! Scala application add the following line to your build.sb file:

`com.github.joaovasques % play-spark-module % 0.1.0`

**Warning**: I am still waiting for Sonatype's approval to publish the library

Now, go your *application.conf* file and add the following line to it:

`play.modules.enabled += "play.modules.io.joaovasques.playspark.PlaySparkModule"`

After this just reload your play project and you are good to go