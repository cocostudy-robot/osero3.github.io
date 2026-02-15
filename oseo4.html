<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>オセロゲーム（CPU対戦）</title>
  <style>
    body {
      font-family: sans-serif;
      text-align: center;
      background: #f5f5f5;
    }
    h1 {
      margin-top: 20px;
    }
    #game {
      margin: 20px auto;
      display: inline-block;
      border: 4px solid #333;
      background: #0a7a0a;
    }
    .row {
      display: flex;
    }
    .cell {
      width: 50px;
      height: 50px;
      border: 1px solid #004000;
      box-sizing: border-box;
      position: relative;
      cursor: pointer;
    }
    .cell.highlight {
      box-shadow: inset 0 0 0 3px yellow;
    }
    .disc {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
    }
    .black {
      background: #000;
    }
    .white {
      background: #fff;
      border: 1px solid #000;
    }
    #info {
      margin-top: 10px;
    }
    #info span {
      margin: 0 10px;
      font-weight: bold;
    }
    #controls {
      margin-top: 15px;
    }
    button {
      padding: 6px 12px;
      margin: 0 5px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <h1>オセロゲーム（黒：あなた vs 白：CPU）</h1>
  <div id="game"></div>

  <div id="info">
    <span id="turnInfo"></span>
    <span>黒: <span id="blackCount">2</span></span>
    <span>白: <span id="whiteCount">2</span></span>
  </div>

  <div id="controls">
    <button id="resetBtn">リセット</button>
  </div>

  <script>
    // 0: 空, 1: 黒(人間), 2: 白(CPU)
    const SIZE = 8;
    let board = [];
    let currentPlayer = 1; // 黒から
    const HUMAN = 1;
    const CPU = 2;

    const gameDiv = document.getElementById('game');
    const turnInfo = document.getElementById('turnInfo');
    const blackCountSpan = document.getElementById('blackCount');
    const whiteCountSpan = document.getElementById('whiteCount');
    const resetBtn = document.getElementById('resetBtn');

    const directions = [
      [-1, -1], [-1, 0], [-1, 1],
      [ 0, -1],          [ 0, 1],
      [ 1, -1], [ 1, 0], [ 1, 1]
    ];

    function initBoard() {
      board = Array.from({ length: SIZE }, () => Array(SIZE).fill(0));
      board[3][3] = 2;
      board[3][4] = 1;
      board[4][3] = 1;
      board[4][4] = 2;
      currentPlayer = HUMAN;
      renderBoard();
      updateInfo();
      if (currentPlayer === CPU) cpuTurn();
    }

    function renderBoard() {
      gameDiv.innerHTML = '';
      for (let y = 0; y < SIZE; y++) {
        const rowDiv = document.createElement('div');
        rowDiv.className = 'row';
        for (let x = 0; x < SIZE; x++) {
          const cellDiv = document.createElement('div');
          cellDiv.className = 'cell';
          cellDiv.dataset.x = x;
          cellDiv.dataset.y = y;

          const value = board[y][x];
          if (value !== 0) {
            const disc = document.createElement('div');
            disc.className = 'disc ' + (value === 1 ? 'black' : 'white');
            cellDiv.appendChild(disc);
          }

          if (currentPlayer === HUMAN && value === 0 && canPlace(x, y, currentPlayer)) {
            cellDiv.classList.add('highlight');
          }

          cellDiv.addEventListener('click', onCellClick);
          rowDiv.appendChild(cellDiv);
        }
        gameDiv.appendChild(rowDiv);
      }
    }

    function onCellClick(e) {
      if (currentPlayer !== HUMAN) return;

      const x = parseInt(e.currentTarget.dataset.x, 10);
      const y = parseInt(e.currentTarget.dataset.y, 10);

      if (!canPlace(x, y, HUMAN)) return;

      placeDisc(x, y, HUMAN);
      nextTurn();
    }

    function nextTurn() {
      currentPlayer = currentPlayer === HUMAN ? CPU : HUMAN;

      if (!hasValidMove(currentPlayer)) {
        currentPlayer = currentPlayer === HUMAN ? CPU : HUMAN;
        if (!hasValidMove(currentPlayer)) {
          endGame();
          return;
        } else {
          if (currentPlayer === CPU) {
            alert('あなたは置ける場所がないためパスです。');
          } else {
            alert('CPUは置ける場所がないためパスです。');
          }
        }
      }

      renderBoard();
      updateInfo();

      if (currentPlayer === CPU) {
        setTimeout(cpuTurn, 400);
      }
    }

    function canPlace(x, y, player) {
      if (board[y][x] !== 0) return false;

      for (const [dx, dy] of directions) {
        let nx = x + dx;
        let ny = y + dy;
        let hasOpponentBetween = false;

        while (nx >= 0 && nx < SIZE && ny >= 0 && ny < SIZE) {
          const v = board[ny][nx];
          if (v === 0) break;
          if (v !== player) {
            hasOpponentBetween = true;
          } else {
            if (hasOpponentBetween) return true;
            break;
          }
          nx += dx;
          ny += dy;
        }
      }
      return false;
    }

    function placeDisc(x, y, player) {
      board[y][x] = player;

      for (const [dx, dy] of directions) {
        let nx = x + dx;
        let ny = y + dy;
        const toFlip = [];

        while (nx >= 0 && nx < SIZE && ny >= 0 && ny < SIZE) {
          const v = board[ny][nx];
          if (v === 0) break;
          if (v !== player) {
            toFlip.push([nx, ny]);
          } else {
            if (toFlip.length > 0) {
              for (const [fx, fy] of toFlip) {
                board[fy][fx] = player;
              }
            }
            break;
          }
          nx += dx;
          ny += dy;
        }
      }
    }

    function hasValidMove(player) {
      for (let y = 0; y < SIZE; y++) {
        for (let x = 0; x < SIZE; x++) {
          if (canPlace(x, y, player)) return true;
        }
      }
      return false;
    }

    function getValidMoves(player) {
      const moves = [];
      for (let y = 0; y < SIZE; y++) {
        for (let x = 0; x < SIZE; x++) {
          if (canPlace(x, y, player)) {
            moves.push({ x, y });
          }
        }
      }
      return moves;
    }

    function countFlipsIfPlaced(x, y, player) {
      let count = 0;
      for (const [dx, dy] of directions) {
        let nx = x + dx;
        let ny = y + dy;
        let temp = 0;
        let hasOpponentBetween = false;

        while (nx >= 0 && nx < SIZE && ny >= 0 && ny < SIZE) {
          const v = board[ny][nx];
          if (v === 0) break;
          if (v !== player) {
            hasOpponentBetween = true;
            temp++;
          } else {
            if (hasOpponentBetween) count += temp;
            break;
          }
          nx += dx;
          ny += dy;
        }
      }
      return count;
    }

    function cpuTurn() {
      const moves = getValidMoves(CPU);
      if (moves.length === 0) {
        nextTurn();
        return;
      }

      // シンプルAI：ひっくり返せる枚数が最大の手を選ぶ
      let bestMove = moves[0];
      let bestScore = -1;
      for (const m of moves) {
        const score = countFlipsIfPlaced(m.x, m.y, CPU);
        if (score > bestScore) {
          bestScore = score;
          bestMove = m;
        }
      }

      placeDisc(bestMove.x, bestMove.y, CPU);
      nextTurn();
    }

    function countDiscs() {
      let black = 0;
      let white = 0;
      for (let y = 0; y < SIZE; y++) {
        for (let x = 0; x < SIZE; x++) {
          if (board[y][x] === 1) black++;
          if (board[y][x] === 2) white++;
        }
      }
      return { black, white };
    }

    function updateInfo() {
      const { black, white } = countDiscs();
      blackCountSpan.textContent = black;
      whiteCountSpan.textContent = white;
      if (currentPlayer === HUMAN) {
        turnInfo.textContent = '手番: 黒（あなた）';
      } else {
        turnInfo.textContent = '手番: 白（CPU）';
      }
    }

    function endGame() {
      const { black, white } = countDiscs();
      let msg = `ゲーム終了！\n黒: ${black}  白: ${white}\n`;
      if (black > white) msg += 'あなたの勝ち！';
      else if (white > black) msg += 'CPUの勝ち！';
      else msg += '引き分け！';
      alert(msg);
    }

    resetBtn.addEventListener('click', () => {
      initBoard();
    });

    initBoard();
  </script>
</body>
</html>
