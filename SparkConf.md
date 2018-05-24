> ### List All Spark Configuration Variables


import org.apache.spark.{SparkConf, SparkContext}

object SparkConfTest {

  var sparkConf = new SparkConf()
    .setMaster("local")
    .setAppName("My Test App")
    .set("spark.driver.allowMultipleContexts", "true")

  def main(args: Array[String]): Unit = {
    var allSparkConfs = sparkContext.getConf

    for (sparkconf<- allSparkConfs.getAll) {
      println(sparkconf)
    }
  }
 }