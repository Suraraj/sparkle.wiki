# SparkContext

### Start Spark Context
***
 
import org.apache.spark._

import org.apache.spark.sparkContext


var sparkConf = new org.apache.spark.()
				.setMaster("local")
				.setAppName("My Test App")
				.set("spark.driver.allowMultipleContexts", "true")

var sparkContext = new SparkContext(sparkConf)

### Stop Spark Context
***

sparkContext.stop