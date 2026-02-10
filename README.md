# ORPHION_WD_03
Implement a Tic-Tac-Toe game. Try to add an "Unbeatable AI" using the Minimax algorithm (optional) or just a standard 2-player mode.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Tic-Tac-Toe</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: #f4f4f4;
        }
        .game { text-align: center; }
        .board {
            display: grid;
            grid-template-columns: repeat(3, 100px);
            grid-gap: 5px;
            margin: 20px auto;
        }
        .cell {
            width: 100px;
            height: 100px;
            font-size: 2.5rem;
            cursor: pointer;
            background: #fff;
            border: 2px solid #333;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        .cell:hover { background: #eaeaea; }
        .status { font-size: 1.2rem; margin-top: 10px; }
        button {
            margin-top: 15px;
            padding: 8px 16px;
            font-size: 1rem;
            cursor: pointer;
        }
    </style>
</head>
<body>

<div class="game">
    <h1>Tic-Tac-Toe</h1>
    <div class="board" id="board"></div>
    <div class="status" id="status">Your turn (X)</div>
    <button onclick="resetGame()">Restart</button>
</div>

<script>
    const boardElement = document.getElementById("board");
    const statusElement = document.getElementById("status");

    let board = Array(9).fill("");
    const HUMAN = "X";
    const ANIMAL = "O";
    let gameOver = false;

    const winPatterns = [
        [0,1,2],[3,4,5],[6,7,8],
        [0,3,6],[1,4,7],[2,5,8],
        [0,4,8],[2,4,6]
    ];

    function createBoard() {
        boardElement.innerHTML = "";
        board.forEach((_, i) => {
            const cell = document.createElement("div");
            cell.className = "cell";
            cell.addEventListener("click", () => handleMove(i));
            boardElement.appendChild(cell);
        });
    }

    function handleMove(index) {
        if (board[index] || gameOver) return;

        board[index] = HUMAN;
        updateBoard();

        if (checkWinner(board)) return;

        statusElement.textContent = "Animal's turn (0)";

        const animalIndex = bestMove();
        if (animalIndex !== undefined) {
            board[animalIndex] = ANIMAL;
            updateBoard();
            checkWinner(board);
        }

        if (!gameOver) {
            statusElement.textContent = "Your turn (X)";
        }
    }

    function updateBoard() {
        document.querySelectorAll(".cell").forEach((cell, i) => {
            cell.textContent = board[i];
        });
    }

    function checkWinner(b) {
        for (let pattern of winPatterns) {
            const [a, b1, c] = pattern;
            if (b[a] && b[a] === b[b1] && b[a] === b[c]) {
                statusElement.textContent =
                    b[a] === HUMAN ? "You win!" : "Animal wins!";
                gameOver = true;
                return true;
            }
        }

        if (!b.includes("")) {
            statusElement.textContent = "It's a draw!";
            gameOver = true;
            return true;
        }
        return false;
    }

    function minimax(newBoard, isMaximizing) {
        if (isWinner(newBoard, ANIMAL)) return 1;
        if (isWinner(newBoard, HUMAN)) return -1;
        if (!newBoard.includes("")) return 0;

        if (isMaximizing) {
            let bestScore = -Infinity;
            newBoard.forEach((cell, i) => {
                if (cell === "") {
                    newBoard[i] = ANIMAL;
                    bestScore = Math.max(bestScore, minimax(newBoard, false));
                    newBoard[i] = "";
                }
            });
            return bestScore;
        } else {
            let bestScore = Infinity;
            newBoard.forEach((cell, i) => {
                if (cell === "") {
                    newBoard[i] = HUMAN;
                    bestScore = Math.min(bestScore, minimax(newBoard, true));
                    newBoard[i] = "";
                }
            });
            return bestScore;
        }
    }

    function bestMove() {
        let bestScore = -Infinity;
        let move;
        board.forEach((cell, i) => {
            if (cell === "") {
                board[i] = ANIMAL;
                let score = minimax([...board], false);
                board[i] = "";
                if (score > bestScore) {
                    bestScore = score;
                    move = i;
                }
            }
        });
        return move;
    }

    function isWinner(b, player) {
        return winPatterns.some(pattern =>
            pattern.every(index => b[index] === player)
        );
    }

    function resetGame() {
        board = Array(9).fill("");
        gameOver = false;
        statusElement.textContent = "Your turn (X)";
        createBoard();
    }

    createBoard();
</script>

</body>
</html>
