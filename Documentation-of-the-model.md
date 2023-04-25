# Documentation of the model

# Game package

## Board

The `Board` struct is used to represent a two-dimensional grid of values, specifically to play a game of Connect Four. The `Board` struct implements the `CustomStringConvertible` and `Hashable` protocols, making it easy to print to the console and compare between instances.

### Properties
- `numberOfRows`: An `Int` that represents the number of rows of the board.
- `numberOfColumns`: An `Int` that represents the number of columns of the board.
- `grid`: A two-dimensional array of optional `Int` values that represents the pieces placed on the board, with `nil` representing an empty space.
- `theGrid`: A computed property that returns the reversed version of `grid`.
- `description`: A computed property that returns a string representation of the board, with "X" representing player 1, "O" representing player 2, and "-" representing an empty space.

### Initializers
- `init(withNumberOfRows: Int = 6, withNumberOfColumns: Int = 7)`: A designated initializer that initializes a board with the specified number of rows and columns. If either of the numbers are less than 1, the initializer will return `nil`.
- `init(withGrid: [[Int?]])`: A designated initializer that initializes a board with the specified grid. If the grid is empty or the rows have different numbers of columns, the initializer will return `nil`.

### Subscript
- `subscript(row: Int, column: Int) -> Int?`: A subscript that returns the piece placed at the specified row and column. If the indices are out of bounds, the subscript will assert.

### Methods
- `insertPiece(from: Int, atColumn: Int) -> BoardResult`: A mutting method that inserts a piece with the specified player ID into the specified column. The method returns a `BoardResult` indicating whether the insertion was successful or not.
- `removePiece(atColumn: Int) -> BoardResult`: A mutating method that removes the top piece from the specified column. The method returns a `BoardResult` indicating whether the removal was successful or not.
- `isFull(atColumn: Int) -> Bool`: A method that returns a Boolean value indicating whether the specified column is full.
- `isFull() -> Bool`: A method that returns a Boolean value indicating whether the entire board is full.

### Private Methods
- `insertPiece(from: Int, atRow: Int, andColumn: Int) -> BoardResult`: A private mutating method that inserts a piece with the specified player ID into the specified row and column. The method returns a `BoardResult` indicating whether the insertion was successful or not.
- `isGridValid(from: [[Int?]]) -> Bool`: A private method tht returns a Boolean value indicating whether the specified grid is valid, i.e., all player IDs are either 1 or 2.
- `isEmpty(from: Int) -> Bool`: A private method that returns a Boolean value indicating whether the specified column is empty.
- `boundsAreValid(atRow: Int, andColumn: Int) -> Bool`: A private method that returns a Boolean value indicating whether the specified row and column indices are within the bounds of the board.


## BoardResult Enum
The `BoardResult` enum is used to represent the outcome of an action taken on the `Board`. It has three cases: 
- `unknow`: The outcome of the action is unknown.
- `ok`: The action was successful.
- `failed(FailedReason)`: The action was unsuccessful and the `FailedReason` case will indicate the reason for the failure.

### FailedReason Enum
The `FailedReason` enum is used to represent the reason for a failed `BoardResult`. It has four cases:
- `outOfBounds`: The action was failed due to being out of bounds of the `Board`.
- `columnFull`: The action was failed due to the selected column being full.
- `invalidPlayerId`: The action was failed due to an invalid player ID being used.
- `columnEmpty`: The action was failed due to the selected column being empty.


## Game Class

The Game class represents a game instance, it contains the inormation about the players, the game rules, the board and the displayer method. It is a standard implementation thata does nothing.

### Properties

- `player1: Player`: The first player.
- `player2: Player`: The second player.
- `rules: Rules`: The game rules.
- `board: Board`: The game board.
- `displayer: (String) -> Void`: The displayer method.

### Initialization

The Game class has a designated initializer `init(withPlayer1:withPlayer2:withRules:withDisplayerType)` that takes 4 parameters:

- `player1: Player`: The first player.
- `player2: Player`: The second player.
- `rules: Rules`: The game rules.
- `displayer: @escaping (String) -> Void`: The displayer method.

The board property is created using the createBoard method from the rules object.

### Methods

- `play()`: This method plays the game.

## ConsoleGame class

A subclass of the `Game` class that implements the `play` function, allowing the game to be played in a console environment.

### Properties
- Inherits `player1`, `player2`, `rules`, `board`, and `displayer` from the `Game` class.

### Initializer
- Calls the initializer of the superclass `Game` and sets the given `displayer` property.

### Methods
- `play`: Implements the main game logic, using the `displayer` closure to output the game state and asking for player inputs.
- `changeCurrentPlayer(withCurrentPlayer:)`: Changes the current player to the other player.
- `processNewPiecesInserted(withPieceInsertedAt:)`: Processes the result of the last piece insertion, updating the game state and outputting the result to the `displayer`.
- `processNewPiecesInserted(withPieceInsertedAt:)`: Processes the result of the last piece insertion, updating the game state and outputting the result to the `displayer`.

--------------------------------------------

# Player package
## Class Player

The `Player` class represents a player in a game. It is a subclass of `CustomStringConvertible` and has two properties: `id` and `name`.

### Properties

- `id`: An `Int` representing the unique identifier of the player.
- `name`: A `String` representing the name of the player.

### Methods

- `play(withBoard:)`: This method takes a `Board` object as its argument and returns an `Int`. It represents the action taken by the player in the game. The method returns 0 by default.

### Initialization

- `init?(withId:withName:)`: This is the designated initializer for the `Player` class. It takes two arguments: `id` and `name`. If the `id` is less than or equal to 0 or the `name` is an empty string, the initializer returns nil. Otherwise, it initializes the properties `id` and `name` with the given values.

### CustomStringConvertible

The `Player` class adopts the `CustomStringConvertible` protoccol. The `description` property is defined as a computed property and returns a string representation of the player in the format `[id] name`.

## Human

A subclass of the `Player` class, representing a human player in a game. 

### Properties

- `scanner`: A closure that captures the input from the user to determine the net move.

### Methods

- `play(withBoard:)`: Overrides the `play(withBoard:)` method of the `Player` class and returns the input obtained from the `scanner` closure.

### Initialization

- `init?(withId:withName:andScanner:)`: Initilizes a new instance of the `Human` class with a player `id`, a `name`, and a `scanner` closure.

## AI

A class that represents an AI player in a game. It inherits from the `Player` class and overrides its `play(withBoard:)` method.

### Properties
- Inherits all properties from the `Player` class

### Methods
- `play(withBoard:) -> Int`: This method returns a random integer representing the column the AI player should place its piece in. It selects the column using the `Int.random(in:)` method and ensuring that the selected column is not full. If all columns are full, the method returns the last randomly selected column.

## MinamaxAI
A class that implements a Minimax algorithm for playing a Connect Four game.

### Properties
- `depth`: The current search depth of the Minimax algorithm.
- `maxDepth`: The maximum search depth of the Minimax algorithm (default is 6).
- `rules`: An instance of the `ClassicRules` class to check the state of the game.

### Initializers
- `MinamaxAI(withId id: Int, withName name: String)`: Initializes an instance of MinamaxAI with an `id` and `name`, and sets the `depth` to the `maxDepth`.

- `MinamaxAI(withId id: Int, withName name: String, withDifficultyLevel level: Int)`: Initializes an instance of MinamaxAI with an `id`, `name`, and a `level` for the difficulty. The `depth` is set to the minimum of `level` and `maxDepth`. If `level` is less than or equal to 0, this initializer will return `nil`.

### Methods
- `play(withBoard board: Board) -> Int: Plays a move using the Minimax algorithm by returning the best column to insert a piece, based on the state of the `board`.
- `minMax(board: inout Board, depth: Int) -> Int`: Recursive function that implements the Minimax algorithm. It returns the best column to insert a piece by minimizing the maximum score that the opponent can get.

--------------------------------------------

# Rules package
## Rules protocol
The Rules protocol defines a set of rules that can be used to play a game on a Board object. It includes information about the minimum and maximum size of the board, the number of tokens in a winning sequence, the number of attempts allowed, the current player's ID, and the current number of attempts.

### Properties

- `minWidth`: The minimum width of the board.
- `maxWidth`: The maximum width of the board.
- `minHeight`: The minimum height of the board.
- `maxHeight`: The maximum height of he board.
- `winSequence`: The length of the winning sequence.
- `numberMaxOfAttempts`: The maximum number of attempts allowed.
- `currentPlayerId`: The id of the current player.
- `currentNumberOfAttempts`: The number of attempts taken so far.

### Methods

- `createBoard()`: Creates a new `Board` object.
- `isValid(atColumn:withBoard:)`: Determines if a move at the specified column is valid.
- `checkWin(board:)`: Check if a player has won the game on the given board.
- `isGameOver(atColumn:withBoard:)`: Determine if the game is over after a move at the specified column on the given board.

## ClassicRules
A class that implements the rules for a classic Connect Four game.

### Properties
- `minWidth`: The minimum width of the game board (`7`)
- `maxWidth`: The maximum width of the game board (`7`)
- `minHeight`: The minimum height of the game board (`6`)
- `maxHeight`: The maximum height of the game board (`6`)
- `winSequence`: The number of pieces required in a sequence to win (`4`)
- `numberMaxOfAttempts`: The maximum number of atempts for a player (`3`)
- `currentPlayerId`: The id of the current player (`1` or `2`)
- `currentNumberOfAttempts`: The number of attempts made by the current player
- `description`: A description of the rules (`"Classic Rules"`)

### Methods
- `createBoard`: Creates a new game board with the specified number of rows and columns.
- `isValid(atColumn:withBoard:)`: Validates a move made by a player at a specific column. If the move is valid, the player order is changed.
- `checkWin(board:)`: Checks if a player has won the game by checking the horizontal, vetical, and diagonal alignments of the pieces on the board.
- `isGameOver(atColumn:withBoard:)`: Checks if the game is over.
- `checkHorizontalAlignment(withBoard:forPlayer:)`: Cheks the horizontal alignment of the pieces for a specific player.
- `checkVerticalAlignment(withBoard:forPlayer:)`: Checks the vertical alignment of the pieces for a specific player.
- `checkRightDiagonalAlignment(withBoard:forPlayer:)`: Checks the right diagonal alignment of the pieces for a specific player.
- `checkLeftDiagonalAlignment(withBoard:forPlayer:)`: Checks the left diagonal alignment of the pieces for a specific player.

### Initialization
- `init`: Initializes an instance of the `ClassicRules` class.


--------------------------------------------

# Utils package

## Coordinate

A struct that represents a two-dimnsional coordinate in space.

### Properties
- `x`: The x-coordinate of the coordinate.
- `y`: The y-coordinate of the coordinate.

### Initialization

init(atX x: Int, atY y: Int)

Initializes a `Coordinate` struct with the given `x` and `y` values.

### Conformances
- `Hashable`: The struct can be used as a key type for dictionaries.
- `CustomStringConvertible`: The struct provides a custom string representation. The `description` property returns a string in the format `"[x;y]"`.

### Equality

public static func ==(lhs: Coordinate, rhs: Coordinate) -> Bool

A `Coordinate` is equal to another `Coordinate` if both `x` and `y` values are equal.


## GameResult Enum

The `GameResult` enum represents the result of a game. It can be either:

- `winner(Int, [Coordinate])`: representing the winning player and the coordinates of the winning sequence.
- `notFinished`: representing the game is not finished.
- `equality`: representing the game nded in a draw.

The `==` operator is overloaded to compare two `GameResult` values. The comparison is done as follows:
- If both values are `notFinished`, returns `true`.
- If both values are `equality`, returns `true`.
- If both values are `winner` with the same player id, returns `true`.
- Returns `false` for all other cases.



