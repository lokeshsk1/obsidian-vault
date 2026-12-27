## Chess: Low Level Design (Java)

---

### 1. Requirements

**Functional:**

- 8×8 board, two players (White, Black) alternating turns, White first
- Six piece types, each with its own movement rules
- Capture opponent pieces
- Detect check, checkmate and stalemate
- A move that leaves your own king in check is illegal
- Maintain move history

**Out of scope (mention verbally):** castling, en passant, pawn promotion, draw by repetition/50-move rule, timers

**Non-Functional:**

- Adding a new piece or variant should not modify existing pieces
- Board knows nothing about turns, and pieces know nothing about players

---

### 2. Core Entities

|Entity|Responsibility|
|---|---|
|`Color`|Enum: WHITE, BLACK|
|`GameStatus`|Enum: ACTIVE, CHECK, CHECKMATE, STALEMATE|
|`Piece` (abstract)|Color + movement rule (`canMove`)|
|`King/Queen/Rook/Bishop/Knight/Pawn`|Concrete movement rules|
|`Cell`|Position (row, col) + optional `Piece`|
|`Board`|8×8 cells, setup, path checks, check detection|
|`Player`|Name + color|
|`Move`|Record of one move (for history/undo)|
|`Game`|Turn management, legality, status updates|

---

### 3. Class Diagram (textual)

```
Game
  ├── Board
  │     └── Cell[8][8]
  │           └── Piece (nullable)
  ├── Player white, black
  ├── Player currentTurn
  ├── GameStatus
  └── List<Move>

Piece (abstract)  ── Template Method: canMove() → isValidMovement()
  ├── King
  ├── Queen
  ├── Rook
  ├── Bishop
  ├── Knight
  └── Pawn

Move
  ├── Player
  ├── Cell from, to
  ├── Piece moved
  └── Piece captured (nullable)
```

---

### 4. Enums

```java
public enum Color {
    WHITE, BLACK;

    public Color opposite() {
        return this == WHITE ? BLACK : WHITE;
    }
}

public enum GameStatus {
    ACTIVE, CHECK, CHECKMATE, STALEMATE
}
```

---

### 5. Core Classes

#### `Cell.java`

```java
public class Cell {
    private final int row;
    private final int col;
    private Piece piece;

    public Cell(int row, int col) {
        this.row = row;
        this.col = col;
    }

    public int getRow()          { return row; }
    public int getCol()          { return col; }
    public Piece getPiece()      { return piece; }
    public void setPiece(Piece p){ this.piece = p; }
    public boolean hasPiece()    { return piece != null; }
}
```

---

#### `Player.java`

```java
public class Player {
    private final String name;
    private final Color color;

    public Player(String name, Color color) {
        this.name = name;
        this.color = color;
    }

    public String getName() { return name; }
    public Color getColor() { return color; }
}
```

---

#### `Move.java`

```java
public class Move {
    private final Player player;
    private final Cell from;
    private final Cell to;
    private final Piece moved;
    private final Piece captured;   // null if no capture

    public Move(Player player, Cell from, Cell to,
                Piece moved, Piece captured) {
        this.player = player;
        this.from = from;
        this.to = to;
        this.moved = moved;
        this.captured = captured;
    }

    public Piece getCaptured() { return captured; }
    public Piece getMoved()    { return moved; }
    public Cell getFrom()      { return from; }
    public Cell getTo()        { return to; }
}
```

---

### 6. Pieces (Template Method)

`canMove()` is final and handles rules common to every piece. Subclasses only supply their own geometry.

#### `Piece.java`

```java
public abstract class Piece {
    private final Color color;

    protected Piece(Color color) {
        this.color = color;
    }

    public Color getColor() { return color; }

    // Template method: common rules, then piece-specific rules
    public final boolean canMove(Board board, Cell from, Cell to) {
        if (from == to) return false;
        if (to.hasPiece() && to.getPiece().getColor() == color) return false;
        return isValidMovement(board, from, to);
    }

    protected abstract boolean isValidMovement(Board board, Cell from, Cell to);

    public abstract char symbol();
}
```

#### `Rook.java`

```java
public class Rook extends Piece {
    public Rook(Color color) { super(color); }

    @Override
    protected boolean isValidMovement(Board board, Cell from, Cell to) {
        boolean straight = from.getRow() == to.getRow()
                        || from.getCol() == to.getCol();
        return straight && board.isPathClear(from, to);
    }

    @Override public char symbol() { return 'R'; }
}
```

#### `Bishop.java`

```java
public class Bishop extends Piece {
    public Bishop(Color color) { super(color); }

    @Override
    protected boolean isValidMovement(Board board, Cell from, Cell to) {
        int dr = Math.abs(to.getRow() - from.getRow());
        int dc = Math.abs(to.getCol() - from.getCol());
        return dr == dc && board.isPathClear(from, to);
    }

    @Override public char symbol() { return 'B'; }
}
```

#### `Queen.java`

```java
public class Queen extends Piece {
    public Queen(Color color) { super(color); }

    @Override
    protected boolean isValidMovement(Board board, Cell from, Cell to) {
        int dr = Math.abs(to.getRow() - from.getRow());
        int dc = Math.abs(to.getCol() - from.getCol());
        boolean straight = dr == 0 || dc == 0;
        boolean diagonal = dr == dc;
        return (straight || diagonal) && board.isPathClear(from, to);
    }

    @Override public char symbol() { return 'Q'; }
}
```

#### `Knight.java`

```java
public class Knight extends Piece {
    public Knight(Color color) { super(color); }

    @Override
    protected boolean isValidMovement(Board board, Cell from, Cell to) {
        int dr = Math.abs(to.getRow() - from.getRow());
        int dc = Math.abs(to.getCol() - from.getCol());
        return (dr == 2 && dc == 1) || (dr == 1 && dc == 2);   // jumps, no path check
    }

    @Override public char symbol() { return 'N'; }
}
```

#### `King.java`

```java
public class King extends Piece {
    public King(Color color) { super(color); }

    @Override
    protected boolean isValidMovement(Board board, Cell from, Cell to) {
        int dr = Math.abs(to.getRow() - from.getRow());
        int dc = Math.abs(to.getCol() - from.getCol());
        return Math.max(dr, dc) == 1;
    }

    @Override public char symbol() { return 'K'; }
}
```

#### `Pawn.java`

```java
public class Pawn extends Piece {
    public Pawn(Color color) { super(color); }

    @Override
    protected boolean isValidMovement(Board board, Cell from, Cell to) {
        // White starts at rows 6-7 and moves toward row 0
        int dir      = getColor() == Color.WHITE ? -1 : 1;
        int startRow = getColor() == Color.WHITE ? 6 : 1;

        int dr = to.getRow() - from.getRow();
        int dc = Math.abs(to.getCol() - from.getCol());

        // Forward 1 (must be empty)
        if (dc == 0 && dr == dir && !to.hasPiece()) return true;

        // Forward 2 from start row (both cells must be empty)
        if (dc == 0 && dr == 2 * dir && from.getRow() == startRow
                && !to.hasPiece() && board.isPathClear(from, to)) return true;

        // Diagonal capture (must have enemy piece; same-color already rejected)
        return dc == 1 && dr == dir && to.hasPiece();
    }

    @Override public char symbol() { return 'P'; }
}
```

---

### 7. Board

```java
public class Board {
    private static final int SIZE = 8;
    private final Cell[][] cells = new Cell[SIZE][SIZE];

    public Board() {
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++)
                cells[r][c] = new Cell(r, c);
        setupPieces();
    }

    private void setupPieces() {
        placeBackRank(0, Color.BLACK);
        placeBackRank(7, Color.WHITE);
        for (int c = 0; c < SIZE; c++) {
            cells[1][c].setPiece(new Pawn(Color.BLACK));
            cells[6][c].setPiece(new Pawn(Color.WHITE));
        }
    }

    private void placeBackRank(int row, Color color) {
        cells[row][0].setPiece(new Rook(color));
        cells[row][1].setPiece(new Knight(color));
        cells[row][2].setPiece(new Bishop(color));
        cells[row][3].setPiece(new Queen(color));
        cells[row][4].setPiece(new King(color));
        cells[row][5].setPiece(new Bishop(color));
        cells[row][6].setPiece(new Knight(color));
        cells[row][7].setPiece(new Rook(color));
    }

    public Cell getCell(int row, int col) {
        if (row < 0 || row >= SIZE || col < 0 || col >= SIZE)
            throw new IllegalArgumentException("Out of board: " + row + "," + col);
        return cells[row][col];
    }

    public int getSize() { return SIZE; }

    /** True if every cell strictly between from and to is empty (straight/diagonal lines only). */
    public boolean isPathClear(Cell from, Cell to) {
        int stepR = Integer.signum(to.getRow() - from.getRow());
        int stepC = Integer.signum(to.getCol() - from.getCol());

        int r = from.getRow() + stepR;
        int c = from.getCol() + stepC;
        while (r != to.getRow() || c != to.getCol()) {
            if (cells[r][c].hasPiece()) return false;
            r += stepR;
            c += stepC;
        }
        return true;
    }

    /** Moves the piece and returns whatever was captured (or null). */
    public Piece movePiece(Cell from, Cell to) {
        Piece captured = to.getPiece();
        to.setPiece(from.getPiece());
        from.setPiece(null);
        return captured;
    }

    /** Reverses movePiece (used for "what if" simulation and undo). */
    public void undoMove(Cell from, Cell to, Piece captured) {
        from.setPiece(to.getPiece());
        to.setPiece(captured);
    }

    public boolean isKingInCheck(Color color) {
        Cell kingCell = findKing(color);
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                Piece p = cells[r][c].getPiece();
                if (p != null && p.getColor() != color
                        && p.canMove(this, cells[r][c], kingCell))
                    return true;
            }
        }
        return false;
    }

    private Cell findKing(Color color) {
        for (Cell[] row : cells)
            for (Cell cell : row)
                if (cell.getPiece() instanceof King
                        && cell.getPiece().getColor() == color)
                    return cell;
        throw new IllegalStateException("King missing for " + color);
    }

    public void display() {
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                Piece p = cells[r][c].getPiece();
                if (p == null) System.out.print(". ");
                else System.out.print(
                    (p.getColor() == Color.WHITE
                        ? p.symbol()
                        : Character.toLowerCase(p.symbol())) + " ");
            }
            System.out.println();
        }
        System.out.println();
    }
}
```

---

### 8. Game (Controller)

```java
import java.util.ArrayList;
import java.util.List;

public class Game {
    private final Board board;
    private final Player white;
    private final Player black;
    private Player currentTurn;
    private GameStatus status;
    private final List<Move> moveHistory;

    public Game(Player white, Player black) {
        this.board = new Board();
        this.white = white;
        this.black = black;
        this.currentTurn = white;
        this.status = GameStatus.ACTIVE;
        this.moveHistory = new ArrayList<>();
    }

    public void makeMove(Player player, int fromRow, int fromCol,
                         int toRow, int toCol) {
        if (status == GameStatus.CHECKMATE || status == GameStatus.STALEMATE)
            throw new IllegalStateException("Game is over.");
        if (player != currentTurn)
            throw new IllegalStateException("Not " + player.getName() + "'s turn.");

        Cell from = board.getCell(fromRow, fromCol);
        Cell to   = board.getCell(toRow, toCol);
        Piece piece = from.getPiece();

        if (piece == null || piece.getColor() != player.getColor())
            throw new IllegalArgumentException("No own piece at source.");
        if (!piece.canMove(board, from, to))
            throw new IllegalArgumentException("Illegal move for " + piece.symbol());
        if (leavesKingInCheck(from, to, player.getColor()))
            throw new IllegalArgumentException("Move leaves your king in check.");

        // Execute
        Piece captured = board.movePiece(from, to);
        moveHistory.add(new Move(player, from, to, piece, captured));

        // Switch turn and update status
        currentTurn = (player == white) ? black : white;
        updateStatus(currentTurn.getColor());
    }

    /** Simulate the move, test own king safety, then undo. */
    private boolean leavesKingInCheck(Cell from, Cell to, Color color) {
        Piece captured = board.movePiece(from, to);
        boolean inCheck = board.isKingInCheck(color);
        board.undoMove(from, to, captured);
        return inCheck;
    }

    private void updateStatus(Color sideToMove) {
        boolean inCheck = board.isKingInCheck(sideToMove);
        boolean hasMove = hasLegalMove(sideToMove);

        if (inCheck && !hasMove)       status = GameStatus.CHECKMATE;
        else if (!inCheck && !hasMove) status = GameStatus.STALEMATE;
        else if (inCheck)              status = GameStatus.CHECK;
        else                           status = GameStatus.ACTIVE;
    }

    private boolean hasLegalMove(Color color) {
        int n = board.getSize();
        for (int fr = 0; fr < n; fr++) {
            for (int fc = 0; fc < n; fc++) {
                Cell from = board.getCell(fr, fc);
                Piece p = from.getPiece();
                if (p == null || p.getColor() != color) continue;

                for (int tr = 0; tr < n; tr++) {
                    for (int tc = 0; tc < n; tc++) {
                        Cell to = board.getCell(tr, tc);
                        if (p.canMove(board, from, to)
                                && !leavesKingInCheck(from, to, color))
                            return true;
                    }
                }
            }
        }
        return false;
    }

    public Player getCurrentTurn()        { return currentTurn; }
    public GameStatus getStatus()         { return status; }
    public Board getBoard()               { return board; }
    public List<Move> getMoveHistory()    { return moveHistory; }
}
```

---

### 9. Main (Driver): Scholar's Mate

```java
public class Main {
    public static void main(String[] args) {
        Player white = new Player("Alice", Color.WHITE);
        Player black = new Player("Bob", Color.BLACK);
        Game game = new Game(white, black);

        // Coordinates are (row, col); row 0 = Black's back rank, row 7 = White's
        game.makeMove(white, 6, 4, 4, 4);   // 1. e4
        game.makeMove(black, 1, 4, 3, 4);   //    e5
        game.makeMove(white, 7, 5, 4, 2);   // 2. Bc4
        game.makeMove(black, 0, 1, 2, 2);   //    Nc6
        game.makeMove(white, 7, 3, 3, 7);   // 3. Qh5
        game.makeMove(black, 0, 6, 2, 5);   //    Nf6
        game.makeMove(white, 3, 7, 1, 5);   // 4. Qxf7#

        game.getBoard().display();
        System.out.println("Status: " + game.getStatus());
    }
}
```

**Output:**

```
r . b q k b . r 
p p p p . Q p p 
. . n . . n . . 
. . . . p . . . 
. . B . P . . . 
. . . . . . . . 
P P P P . P P P 
R N B . K . N R 

Status: CHECKMATE
```

---

### 10. Design Patterns Used

|Pattern|Where|Why|
|---|---|---|
|**Template Method**|`Piece.canMove()` → `isValidMovement()`|Common rules (same-color capture, no-op move) written once|
|**Polymorphism / Strategy-like**|Piece subclasses|Each piece owns its movement rule; no giant `switch` on piece type|
|**Command-ready**|`Move`|Stores everything needed for undo/replay|
|**Single Responsibility**|`Board` (geometry, check detection), `Game` (turns, legality, status)|Board never knows about players|

---

### 11. Extensibility Points

| What                    | How                                                                          |
| ----------------------- | ---------------------------------------------------------------------------- |
| **Castling**            | Add `hasMoved` to `King`/`Rook`; handle in `Game.makeMove` as a special move |
| **En passant**          | Use last entry of `moveHistory` to validate in `Pawn`                        |
| **Pawn promotion**      | After move, if pawn reaches last row, replace piece with chosen type         |
| **Undo**                | Pop `Move` from history and call `board.undoMove(...)`                       |
| **Chess variants**      | Subclass `Board` to change the setup, add new `Piece` subclasses             |
| **Move notation (PGN)** | Convert `(row, col)` ↔ `e2`/`e4` in a separate `NotationUtil`                |
| **Timers**              | Add a `Clock` per player, checked in `Game.makeMove`                         |
| **AI player**           | Generate legal moves (reuse `hasLegalMove` loop) and pick one by strategy    |

---

### Interview Tip

Stress these three decisions:

1. **Polymorphic pieces** instead of `if (type == ROOK)` chains.
2. **Template Method** so shared capture rules aren't duplicated.
3. **Simulate-and-undo** to enforce "can't leave your king in check" without copying the board.

Skip castling, en passant and promotion in the code, but say you would handle them via `moveHistory` and special-move handling in `Game`.