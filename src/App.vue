<template>
  <div class="app">

    <aside class="sidebar">
      <div class="logo">♛ GLORY ACADEMY</div>

      <nav class="menu">
        <div class="menu-item active">Active Game</div>
        <div class="menu-item">Post Match</div>
        <div class="menu-item">Puzzles</div>
        <div class="menu-item">Friends</div>
      </nav>

      <div class="resign">🚩 Resign</div>
    </aside>

    <main class="main">

      <header class="header">
        <div class="title">
          1v1 S&D MULTIPLAYER GAME
          <span>Player 1 vs Player 2</span>
        </div>
        <div class="settings">⚙️</div>
      </header>

      <div class="board-wrapper">
        <div class="board">
          <div class="square" v-for="i in 64" :key="i"></div>
        </div>
      </div>

      <footer class="footer">
        <div class="player">
          <div class="avatar"></div>
          <span>You</span>
        </div>

        <div class="timer">
          05:42
          <small>Your Turn</small>
        </div>
      </footer>

    </main>

  </div>
</template>

<style>


* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

html, body {
  width: 100%;
  height: 100%;
}


.app {
  display: flex;
  width: 100vw;
  height: 100vh;
  background: radial-gradient(circle at top, #1a1f3c, #0b0f1f);
  color: #ffffff;
  overflow: hidden;
}

.sidebar {
  width: 240px;
  background: linear-gradient(180deg, #0b1230, #070b1a);
  padding: 20px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.logo {
  font-size: 14px;
  font-weight: bold;
  color: #4da3ff;
  margin-bottom: 30px;
}

.menu-item {
  padding: 14px 18px;
  margin: 2px 0;
  border-radius: 8px;
  color: #a0a0a0;
}

.menu-item.active {
  background: #1e4fff;
  color: #ffffff;
}

.resign {
  color: #ff4d4d;
  font-size: 14px;
}


.main {
  flex: 1;
  display: flex;
  flex-direction: column;
  height: 100%;
}


.header {
  height: 70px;
  padding: 0 30px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.title {
  text-align: center;
  font-size: 14px;
}

.title span {
  display: block;
  font-size: 12px;
  color: #aaaaaa;
}

.settings {
  font-size: 18px;
}


.board-wrapper {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
}
.board {
  display: grid;
  grid-template-columns: repeat(8, 60px);
  grid-template-rows: repeat(8, 60px);
  gap: 0;
  border: 6px solid #6b4a2d;
  background: #6b4a2d;
}


.square {
  width: 60px;
  height: 60px;
}


.square:nth-child(16n + 1),
.square:nth-child(16n + 3),
.square:nth-child(16n + 5),
.square:nth-child(16n + 7),
.square:nth-child(16n + 10),
.square:nth-child(16n + 12),
.square:nth-child(16n + 14),
.square:nth-child(16n + 16) {
  background: #f0e6d2;
}

.square:nth-child(16n + 2),
.square:nth-child(16n + 4),
.square:nth-child(16n + 6),
.square:nth-child(16n + 8),
.square:nth-child(16n + 9),
.square:nth-child(16n + 11),
.square:nth-child(16n + 13),
.square:nth-child(16n + 15) {
  background: #7a4f2a;
}


.footer {
  height: 80px;
  padding: 0 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}


.player {
  display: flex;
  align-items: center;
  gap: 8px;
}

.avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: #3b82f6;
}


.timer {
  background: #1e40ff;
  padding: 10px 18px;
  border-radius: 10px;
  text-align: center;
  font-weight: bold;
}

.timer small {
  display: block;
  font-size: 10px;
  color: #cbd5ff;
}


</style>

