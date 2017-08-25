Currently I use the demo in official website, remove the mutual object Writable. This is perfectly working in my current project. But I still have a few questions about replaybatchsize. In my opinion, replaybatchsize means the number of events consumed when event handler is called. In other words, replaybatchsize is the threshold value which will trigger write method to be called.

Where we set replaybatchsize equals to 16, we put some logs into write method and event handler (onEvent). Here we found, once we place one order, EOrderSubmitted executes the add method, at the same time write() method is called twice when the lastSequenceNr remains the same. How could I use replaybatchsize to optimise the system. For example, if there are 5 writers extending EventSourcedWriter, every writer has a variable batch to collect information during event processing. For each writer, is it a serial processing? For a system, are these five writers working in parallel condition to use 5 independent batch and call write method, in order to interact with database. Thank you very much.

Chenyi

```
Write() is called, snr===========5 and batch = Vector()
EOrderSubmitted-started:
EOrderSubmitted-finished:Vector(slick.jdbc.JdbcActionComponent$InsertActionComposerImpl$SingleInsertAction@4dfe72f4)
Write() is called, snr===========5 and batch = Vector(slick.jdbc.JdbcActionComponent$InsertActionComposerImpl$SingleInsertAction@4dfe72f4)

Write() is called, snr===========7 and batch = Vector()
EOrderSubmitted-started:
EOrderSubmitted-finished:Vector(slick.jdbc.JdbcActionComponent$InsertActionComposerImpl$SingleInsertAction@5a734543)
Write() is called, snr===========7 and batch = Vector(slick.jdbc.JdbcActionComponent$InsertActionComposerImpl$SingleInsertAction@5a734543)

Write() is called, snr===========9 and batch = Vector()
EOrderSubmitted-started:
EOrderSubmitted-finished:Vector(slick.jdbc.JdbcActionComponent$InsertActionComposerImpl$SingleInsertAction@36327e33)
Write() is called, snr===========9 and batch = Vector(slick.jdbc.JdbcActionComponent$InsertActionComposerImpl$SingleInsertAction@36327e33)

```


```
class OrderWriter(
  marketId: MarketId,
  override val eventLog: ActorRef,
  val module: BullPersistenceModule
)
    extends EventsourcedWriter[Long, Unit] with MarketCommon {

  override val id = marketId + "-order-writer"
  override def aggregateId = Some(MARKET_UPDATE_AGGREGATION_ID)
  implicit val marketDirection = marketId.direction

  val db = module.db

  /**
   * Batch of Cassandra update statements collected during event processing.
   */
  var batch: Vector[DBIO[Any]] = Vector.empty

  /**
   * Suspends replay after 16 events, triggers a `write` and then continues
   * with the next 16 events. This is implements event replay backpressure,
   * needed if writing to the database is slower than replaying from the
   * `eventLog` (which is usually the case).
   */
  override def replayBatchSize: Int = 16

  override def onCommand = {
    case _ =>
  }

  /**
   * Asynchronously writes the prepared update `batch` to the database
   * together with the sequence number of the last processed event. After
   * having submitted the batch, it is cleared so that further events can
   * be processed while the write is in progress.
   */
  override def write(): Future[Unit] = {
    val snr = lastSequenceNr
    println(s"Write() is called, snr===========${snr} and batch = ${batch}")
    val res = for {
      _ <- Future.sequence(batch.map(stmt =>
        db.run(stmt)))
      _ <- db.run(module.writerProgresses.replaceId(id, snr))
    } yield ()
    batch = Vector.empty // clear batch
    res
  }

  /**
   * Reads the sequence number of the last update. This method is called only
   * once during writer initialization (after start or restart).
   */
  def read(): scala.concurrent.Future[Long] = {
    db.run(module.writerProgresses.getsequenceNr(id)).map {
      result =>
        result match {
          case Some(x) => x._2
          case None => 0L
        }
    }
  }
  /**
   * Handles the `read` result by returning the read value + 1, indicating the
   * start position for further reads from the event log.
   */
  override def readSuccess(result: Long): Option[Long] = Some(result + 1L)

  /**
   * Prepares an update `batch` from handled events that is written to the
   * database when `write` is called. An event handler never writes to the
   * database directly.
   */
  override def onEvent = {
    case EOrderSubmitted(Some(order), matches, takerAdded, lastMakerRemoved) =>
      onThisMarket(marketDirection, order.getDirection) {
        batch = batch :+ module.orders.saveOrderEntity(order.toEntity)
        println("EOrderSubmitted-started:")
        println(s"EOrderSubmitted-finished:${batch}")
        matches.foreach {
          m => batch = batch :+ module.orders.updateOrder(m.getMakerUpdate.getCurrent.toEntity)
        }
      }

    case EOrderCancelled(Some(order)) =>
      onThisMarket(marketDirection, order.getDirection) {
        println("EOrderCancelled-started:")
        batch = batch :+ module.orders.cancelOrder(order.toEntity)
        println(s"EOrderCancelled-finished: ${batch}")
      }
  }
}
```