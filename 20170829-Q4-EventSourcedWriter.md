This is the realization of read method. There would be a writerProgresses table including a actor id and relative sequence number. I think method read() and readSuccess has already avoid constraint violations, because there is a last sen
```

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