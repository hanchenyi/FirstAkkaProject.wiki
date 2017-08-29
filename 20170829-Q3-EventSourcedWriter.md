Hi, I met a problem when I restart EventSourcedWriter. There are write failed happens due to mysql error (Duplicate entry 'fd89e09a312055e0f4661067fad1c65c' for key 'idx_order_id'). I am not sure that there is duplicate events existing in the snapshot of EventSourcedWriter. When I restart the EventSourcedWriter, same events are consumed, conflict of mysql insert happens.

I would like to ask does replicate events are replayed when EventSourcedWriter restart ? Here is the running log.

```
[ERROR] [08/29/2017 11:07:06.434] [nextex-bull-akka.actor.default-dispatcher-3] [akka://nextex-bull/user/btc-cny-order-writer/singleton] write failed
com.rbmhtechnology.eventuate.EventsourcedWriter$WriteException: write failed
	at com.rbmhtechnology.eventuate.EventsourcedWriter$class.writeFailure(EventsourcedWriter.scala:156)
	at io.dong.nextex.bull.market.OrderWriter.writeFailure(OrderWriter.scala:33)
	at com.rbmhtechnology.eventuate.EventsourcedWriter$$anonfun$com$rbmhtechnology$eventuate$EventsourcedWriter$$initiatingWrite$1.applyOrElse(EventsourcedWriter.scala:230)
	at scala.PartialFunction$OrElse.applyOrElse(PartialFunction.scala:170)
	at akka.actor.Actor$class.aroundReceive(Actor.scala:497)
	at io.dong.nextex.bull.market.OrderWriter.aroundReceive(OrderWriter.scala:33)
	at akka.actor.ActorCell.receiveMessage(ActorCell.scala:526)
	at akka.actor.ActorCell.invoke(ActorCell.scala:495)
	at akka.dispatch.Mailbox.processMailbox(Mailbox.scala:257)
	at akka.dispatch.Mailbox.run(Mailbox.scala:224)
	at akka.dispatch.Mailbox.exec(Mailbox.scala:234)
	at scala.concurrent.forkjoin.ForkJoinTask.doExec(ForkJoinTask.java:260)
	at scala.concurrent.forkjoin.ForkJoinPool$WorkQueue.runTask(ForkJoinPool.java:1339)
	at scala.concurrent.forkjoin.ForkJoinPool.runWorker(ForkJoinPool.java:1979)
	at scala.concurrent.forkjoin.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:107)
Caused by: com.mysql.jdbc.exceptions.jdbc4.MySQLIntegrityConstraintViolationException: Duplicate entry 'fd89e09a312055e0f4661067fad1c65c' for key 'idx_order_id'
	at sun.reflect.GeneratedConstructorAccessor12.newInstance(Unknown Source)
	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.lang.reflect.Constructor.newInstance(Constructor.java:422)
	at com.mysql.jdbc.Util.handleNewInstance(Util.java:411)
	at com.mysql.jdbc.Util.getInstance(Util.java:386)
	at com.mysql.jdbc.SQLError.createSQLException(SQLError.java:1040)
	at com.mysql.jdbc.MysqlIO.checkErrorPacket(MysqlIO.java:4096)
	at com.mysql.jdbc.MysqlIO.checkErrorPacket(MysqlIO.java:4028)
	at com.mysql.jdbc.MysqlIO.sendCommand(MysqlIO.java:2490)
	at com.mysql.jdbc.MysqlIO.sqlQueryDirect(MysqlIO.java:2651)
	at com.mysql.jdbc.ConnectionImpl.execSQL(ConnectionImpl.java:2734)
	at com.mysql.jdbc.PreparedStatement.executeInternal(PreparedStatement.ja

```

Currently, my solution is adding a error processing part in writer method of Writer.

```
  override def write(): Future[Unit] = {
    val snr = lastSequenceNr
    val res = for {
      _ <- Future.sequence(batch.map(stmt =>
        db.run(stmt).recover {
          case e: MySQLIntegrityConstraintViolationException => log.info(s"Duplicate entry, the entry has been saved")
          case e: Throwable =>
            log.error(s"${e.getMessage}")
            throw e
        }))
      _ <- db.run(module.writerProgresses.replaceId(id, snr))
    } yield ()
    batch = Vector.empty // clear batch
    res
  }
```