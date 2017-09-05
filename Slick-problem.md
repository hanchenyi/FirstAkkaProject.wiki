Hi, I am new to Slick. Our project is based on eventuate and slick. Here is a problem with database processing.
The error is as follows. Who have some idea with it ? Thank you very much.

```
2017-09-05 02:02:08,983 [ForkJoinPool-3-worker-1] ERROR [OrderWriter] [OrderWriter.scala:79] [trace=,span=,parent=,name=,appname=,begintime=] - Task slick.basic.BasicBackend$DatabaseDef$$anon$2@7874520f rejected from slick.util.AsyncExecutor$$anon$2$$anon$1@1711eed[Running, pool size = 20, active threads = 20, queued tasks = 1000, completed tasks = 22456777]
```
Here is the database setting

```
db {
  default {
    profile = "slick.jdbc.MySQLProfile$"
    maxConnections = 100
    minConnections = 20
    numThreads = 20
    maxLifetime = 0
    db = {
      url = "jdbc:mysql://127.0.0.1:3306/exchange_customer_mycat_0?characterEncoding=UTF-8&useSSL=false"
      driver = com.mysql.jdbc.Driver
      user = "root"
      password = "111111"
    }
  }
}
```
What is the appropriate parameters of numThreads and min and max Connections ?