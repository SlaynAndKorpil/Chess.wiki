**Outdated**

An example implementation of the I/O interface in the framework:
```
package example

import chess.framework.BoardStatus.GameResult._
import chess.framework.{ChessIO, ChessBoard}
import chess.framework.Input._

class ExampleIO extends ChessIO {
  override var board: ChessBoard = ChessBoard.classicalBoard(this) //Overridden to widen the access privileges

  /** This is called when the player should decide if he agrees to a draw. */
  override def showDrawOffer(): Unit = println("Do you want a draw?")

  /** This is called when the draw offer should be closed. */
  override def removeDrawOffer(): Unit = {}

  /** This is called when the board expects a [[chess.framework.Input.Promotion]] as input. */
  override def showPromotion(): Unit = println("Choose for promotion: [Q], [R], [B], [N]")

  /** This is called when the promotion option should disappear. */
  override def removePromotion(): Unit = ()

  /** This is called when a takeback is proposed. */
  override def showTakeback(): Unit = println("Do you want to allow your opponent a takeback?")

  /** This is called when the takeback option should disappear. */
  override def removeTakeback(): Unit = ()

  /**
    * This method gets called when the current game ended to display the result.
    *
    * @param result the result that can/ should be displayed to the user.
    */
  override def showEnded(result: GameResult): Unit = {
    val message = result match {
      case WhiteWins(reason) => s"White wins due to $reason"
      case BlackWins(reason) => s"Black wins due to $reason"
      case Draw(reason) => s"Draw due to $reason"
    }
    println(message)
  }

  /**
    * This method should update the output (e.g a GUI) and reload the data
    * from the [[chess.framework.ChessIO#board]] into the data structure you are using.
    *
    * @usecase this method gets called by the `receiveInput` method whenever the board gets updated.
    */
  override def update(): Unit = println(board.toString)
}
```
version: [Update #23](https://github.com/SlaynAndKorpil/Chess/commit/9207e45efab747fdd2870f37317743bafb67ca47)
**Outdated**