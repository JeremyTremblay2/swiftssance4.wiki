# Class diagram of the project

```plantuml
@startuml

struct Board {
  - numberOfRows: Int
  - numberOfColumns: Int
  - grid: [[Int?]]
  + theGrid: [[Int?]]
  + description: String
  + init?(withNumberOfRows: Int, withNumberOfColumns: Int)
  + init?(withGrid: [[Int?]])
  + subscript(row: Int, column: Int) -> Int?
  + insertPiece(from: Int, atColumn: Int) -> BoardResult
  + removePiece(atColumn: Int) -> BoardResult
  + isFull(atColumn: Int) -> Bool
  + isFull() -> Bool
  - insertPiece(from: Int, atRow: Int, andColumn: Int) -> BoardResult
  - boundsAreValid(atRow: Int, andColumn: Int) -> Bool
  - isGridValid(from: [[Int?]]) -> Bool
  - isEmpty(from: Int) -> Bool
}

protocol CustomStringConvertible {
  + description: String
}

protocol Hashable {
  + hash(into hasher: inout Hasher)
  + ==(lhs: Coordinate, rhs: Coordinate) -> Bool
}

enum BoardResult {
  -unknow
  -ok
  -failed: FailedReason
  +==(lhs: BoardResult, rhs: BoardResult) -> Bool
}

enum FailedReason {
  -outOfBounds
  -columnFull
  -invalidPlayerId
  -columnEmpty
  +==(lhs: FailedReason, rhs: FailedReason) -> Bool
}

class Game {
  -player1: Player
  -player2: Player
  -rules: Rules
  -board: Board
  -displayer: (String) -> Void
  +init(withPlayer1: Player, withPlayer2: Player, withRules: Rules, withDisplayerType: (String) -> Void)
  +play()
}

class ConsoleGame {
  +play()
  +changeCurrentPlayer(withCurrentPlayer: inout Player)
  -processNewPiecesInserted(withPieceInsertedAt: Int) -> Bool
}

class Player {
  +let id: Int
  +let name: String
  +description: String
  +init?(withId: Int, withName: String)
  +play(withBoard: Board) -> Int
}

class Human {
  -private let scanner: () -> Int
  +init?(withId: Int, withName: String, andScanner: @escaping () -> Int)
  +override play(withBoard: Board) -> Int
}

class AI {
  +play(withBoard board: Board) -> Int
}

class MinamaxAI {
  -depth: Int
  -maxDepth: Int = 6
  -rules: ClassicRules
  
  +play(withBoard: Board): Int
  +init?(withId: Int, withName: String)
  +init?(withId: Int, withName: String, withDifficultyLevel: Int)
  +minMax(board: inout Board, depth: Int): Int
}

struct Coordinate {
  var x: Int
  var y: Int
  + init(atX x: Int, atY y: Int)
  + hash(into hasher: inout Hasher)
  + ==(lhs: Coordinate, rhs: Coordinate) -> Bool
  + description: String
}

enum GameResult {
  - winner(Int, [Coordinate])
  - notFinished
  - equality
}

protocol Rules {
  var minWidth: Int
  var maxWidth: Int
  var minHeight: Int
  var maxHeight: Int
  var winSequence: Int
  var numberMaxOfAttemps: Int
  var currentPlayerId: Int
  var currentNumberOfAttemps: Int
  +createBoard() : Board
  +isValid(column: Int, board: Board) : Bool
  +checkWin(board: Board) : GameResult
  +isGameOver(column: Int, board: Board) : GameResult
}

class ClassicRules {
+minWidth : Int
+maxWidth : Int
+minHeight : Int
+maxHeight : Int
+winSequence : Int
+numberMaxOfAttemps : Int
+currentPlayerId : Int
+currentNumberOfAttemps : Int
+description : String

+createBoard() : Board
+isValid(column : Int, board : Board) : Bool
+checkWin(board : Board) : GameResult
+isGameOver(column : Int, board : Board) : GameResult
-checkHorizontalAlignment(board : Board, playerId : Int) : (Bool, [Coordinate]?)
-checkVerticalAlignment(board : Board, playerId : Int) : (Bool, [Coordinate]?)
-checkRightDiaonalAlignment(board : Board, playerId : Int) : (Bool, [Coordinate]?)
-checkLeftDiagonalAlignment(board : Board, playerId : Int) : (Bool, [Coordinate]?)
-hasPlayerWon(board : Board, playerId : Int) : GameResult
-changePlayerOrder()
}

Board ..|> CustomStringConvertible
Board ..|> Hashable
Board ..> BoardResult
BoardResult ..> FailedReason
Game <|-- ConsoleGame
Game --> Player
Game --> Rules
Game --> Board

Player ..|> CustomStringConvertible
Player ..> Board

Player <|-- Human

Player <|-- AI

MinamaxAI --|> AI

Coordinate ..|> Hashable
Coordinate ..|> CustomStringConvertible

Rules ..|> CustomStringConvertible
Rules ..> GameResult

ClassicRules <|.. Rules

@enduml
```
*Class diagram of the project*