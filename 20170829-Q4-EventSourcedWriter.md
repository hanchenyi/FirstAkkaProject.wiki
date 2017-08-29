This is the realization of read method. There would be a writerProgresses table including a actor id and relative sequence number. I think method read() and readSuccess has already avoid constraint violations, and also there is a variable named `lastSequenceNr` in write method in order to remember the sequence number of last processed event. 

I would like to ask could these constraint conditions solve the problem of you mentioned? (it may be that the writer is re-attempting to write them after a restart if it crashed before deleting them.)
 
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

```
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
```