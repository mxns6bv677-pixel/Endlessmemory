# Endlessmemory<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Endless Memory Game</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
  font-family: Arial, sans-serif;
  background: #111;
  color: white;
  text-align: center;
  margin: 0;
  padding: 0;
}

h1 {
  margin-top: 10px;
}

#stats {
  display: flex;
  justify-content: space-around;
  margin: 10px;
  font-size: 16px;
}

#game {
  display: grid;
  gap: 10px;
  justify-content: center;
  margin: 20px auto;
}

.card {
  width: 60px;
  height: 60px;
  background: #444;
  font-size: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  border-radius: 8px;
  user-select: none;
}

.card.revealed {
  background: #222;
  cursor: default;
}

button {
  padding: 10px 15px;
  font-size: 16px;
  margin: 10px;
  cursor: pointer;
}
</style>
</head>

<body>

<h1>🧠 Endless Memory Game</h1>

<div id="stats">
  <div>❤️ Lives: <span id="lives">5</span></div>
  <div>⏱ Time: <span id="time">0</span>s</div>
  <div>🏆 Level: <span id="level">1</span></div>
</div>

<div>⭐ High Score: <span id="highScore">1</span></div>

<div id="game"></div>

<button onclick="startGame()">Restart</button>

<script>
let level = 1;
let lives = 5;
let time = 0;
let timer;
let firstCard = null;
let lock = false;

const themes = [
  ["🍎","🍌","🍇","🍓","🍒","🍍"],
  ["🐶","🐱","🐭","🐹","🐰","🦊"],
  ["⚔️","🛡️","🏹","🪄","🐉","👑"],
  ["🌲","🍄","🌕","🦉","🕷️","🔥"],
  ["👻","🎃","💀","🕯️","🦇","🕸️"]
];

let highScore = localStorage.getItem("memoryHighScore") || 1;
document.getElementById("highScore").textContent = highScore;

function startGame() {
  clearInterval(timer);
  time = 0;
  lives = 5;
  document.getElementById("lives").textContent = lives;
  document.getElementById("time").textContent = time;
  document.getElementById("level").textContent = level;

  timer = setInterval(() => {
    time++;
    document.getElementById("time").textContent = time;
  }, 1000);

  buildBoard();
}

function buildBoard() {
  const game = document.getElementById("game");
  game.innerHTML = "";

  const size = Math.min(4 + Math.floor(level / 2), 6);
  game.style.gridTemplateColumns = `repeat(${size}, 60px)`;

  const theme = themes[level % themes.length];
  const neededPairs = Math.floor((size * size) / 2);
  let cards = [];

  for (let i = 0; i < neededPairs; i++) {
    const emoji = theme[i % theme.length];
    cards.push(emoji, emoji);
  }

  cards.sort(() => Math.random() - 0.5);

  cards.forEach(emoji => {
    const card = document.createElement("div");
    card.className = "card";
    card.textContent = "";
    card.dataset.emoji = emoji;

    card.onclick = () => flipCard(card);
    game.appendChild(card);
  });
}

function flipCard(card) {
  if (lock || card.classList.contains("revealed")) return;

  card.textContent = card.dataset.emoji;
  card.classList.add("revealed");

  if (!firstCard) {
    firstCard = card;
    return;
  }

  if (firstCard.dataset.emoji === card.dataset.emoji) {
    firstCard = null;
    checkWin();
  } else {
    lock = true;
    setTimeout(() => {
      card.textContent = "";
      firstCard.textContent = "";
      card.classList.remove("revealed");
      firstCard.classList.remove("revealed");
      firstCard = null;
      lives--;
      document.getElementById("lives").textContent = lives;
      lock = false;

      if (lives <= 0) gameOver();
    }, 800);
  }
}

function checkWin() {
  const remaining = document.querySelectorAll(".card:not(.revealed)");
  if (remaining.length === 0) {
    level++;
    if (level > highScore) {
      highScore = level;
      localStorage.setItem("memoryHighScore", highScore);
      document.getElementById("highScore").textContent = highScore;
    }
    document.getElementById("level").textContent = level;
    setTimeout(startGame, 800);
  }
}

function gameOver() {
  clearInterval(timer);
  alert("Game Over! You reached level " + level);
  level = 1;
  startGame();
}

startGame();
</script>

</body>
</html>
