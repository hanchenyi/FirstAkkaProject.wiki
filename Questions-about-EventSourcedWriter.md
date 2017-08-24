Hi, I am new to eventuate and I met some questions about EventSourcedWriter. Here we have two actors, one is Abstract writer which extends EventSourcedWriter. The other is order writer which extends Abstract writer. 

Basically, when onEvent of order writer is called, Event EOrderSubmitted or EOrderCancelled receive messages, the item information will be added into the batch of each Writable respectively by add method. 

Currently Where I did insert item into each batches, the Abstract writer will call the write() method to execute the DBIO action which belongs to database action, here we use slick based on scala. But we found there would be missed item in batches, because it is about asynchronous action.

When we place 100 orders one by one, there are less than 100 orders in database, which means the item message in each batch are lost. Is there anyone familiar with eventuate? Thank you very much!

Chenyi

#### Abstract writer
```
import com.rbmhtechnology.eventuate._

trait Writable[T] {
  var batch = Seq.empty[T]
  def add(item: T) = { batch :+= item }
  def clear() = { batch = Seq.empty[T] }
  def itemToDBIO(item: T): DBIO[Any]
}

trait AbstractWriter[T] extends EventsourcedWriter[Long, Unit] {
  val module: PersistenceModule
  val db = module.db
  var writables = Seq.empty[Writable[T]]

  def addWritable(writable: Writable[T]) = writables :+= writable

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
   * Asynchronously writes the prepared update `batch` to the database
   * together with the sequence number of the last processed event. After
   * having submitted the batch, it is cleared so that further events can
   * be processed while the write is in progress.
   */
  override def write(): scala.concurrent.Future[Unit] = Future {
    val snr = lastSequenceNr

    for {
      _ <- Future.sequence(
        writables.map { writable =>
        writable.batch.map {
          item =>
            db.run(writable.itemToDBIO(item))
        }
      }.flatten
      )
      _ <- db.run(module.writerProgresses.replaceId(id, snr))
      _ = writables.map(_.clear)
    } yield (Unit)
  }

  /**
   * Handles the `read` result by returning the read value + 1, indicating the
   * start position for further reads from the event log.
   */
  override def readSuccess(result: Long): Option[Long] = Some(result + 1L)

  }
}

```

#### Order writer
```
class OrderWriter(
  marketId: MarketId,
  override val eventLog: ActorRef,
  val module: PersistenceModule
)
    extends AbstractWriter[Order] with MarketCommon {

  override val id = marketId + "-order-writer"
  override def aggregateId = Some(MARKET_UPDATE_AGGREGATION_ID)
  implicit val marketDirection = marketId.direction

  val insertWritable = new Writable[Order] {

    def itemToDBIO(order: Order) = {
      module.orders.saveOrderEntity(order.toEntity)
    }
  }

  val updateWritable = new Writable[Order] {

    def itemToDBIO(order: Order) = {
      module.orders.updateOrder(order.toEntity)
    }
  }

  val cancelWritable = new Writable[Order] {

    def itemToDBIO(order: Order) = {
      module.orders.cancelOrder(order.toEntity)
    }
  }

  addWritable(insertWritable)
  addWritable(updateWritable)
  addWritable(cancelWritable)

  override def onCommand = {
    case _ =>
  }

  override def onEvent = {
    case EOrderSubmitted(Some(order), matches, takerAdded, lastMakerRemoved) =>
      onThisMarket(marketDirection, order.getDirection) {
        insertWritable.add(order)
        matches.foreach { m => updateWritable.add(m.getMakerUpdate.getCurrent) }
      }

    case EOrderCancelled(Some(order)) =>
      onThisMarket(marketDirection, order.getDirection) {
        cancelWritable.add(order)
      }
  }

}
```