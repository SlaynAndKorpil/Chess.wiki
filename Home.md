An example implementation of the I/O interface in the framework via java:
```
package test.test;

import chess.framework.ChessBoard$;
import chess.framework.Input.Input;
import chess.framework.JavaInterfacing.*;
import chess.framework.JavaInterfacing.Reactions.*;

public class TestImpl extends JChessIO {
    public TestImpl() {
        super(ChessBoard$.MODULE$::classicalBoard);
        addReaction(new ReactToAll(event -> System.out.println("catch all: "+event.toString())));
        addReaction(new ShowEndedReaction(event -> {
            String result = event.result().toString();
            System.out.println("game ended with " + result);
        }));
        addReaction(new ShowDrawOfferReaction(event -> System.out.println("show draw offer: " + event.toString())));
        addReaction(new RemoveDrawOfferReaction(x -> System.out.println("remove draw offer: " + x.toString())));
        update();
    }

    public void update() {
        System.out.println(chessBoard.toString());
    }

    public void giveInput(Input<?> input) {
        super.giveInput(input);
    }
}

```