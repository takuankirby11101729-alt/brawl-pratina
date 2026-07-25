<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BRAWL ARENA</title>
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>
  <!-- ── LOBBY ── -->
  <div id="lobby">
    <div class="lobby-bg"></div>
    <div class="lobby-card">
      <div class="logo">
        <span class="logo-brawl">BRAWL</span>
        <span class="logo-arena">ARENA</span>
      </div>
      <p class="lobby-sub">最大4人リアルタイム対戦</p>

      <div class="form-group">
        <label>プレイヤー名</label>
        <input id="nameInput" type="text" placeholder="名前を入力" maxlength="12" value="">
      </div>

      <div class="form-group">
        <label>ルームID（空白でメインルーム）</label>
        <input id="roomInput" type="text" placeholder="room-123" maxlength="20">
      </div>

      <div class="form-group">
        <label>ブロウラー選択</label>
        <div class="brawler-grid" id="brawlerGrid"></div>
      </div>

      <button id="playBtn" class="btn-play">バトル開始！</button>

      <div class="controls-hint">
        <span>🕹 WASD / 矢印：移動</span>
        <span>🖱 マウス：照準</span>
        <span>左クリック：攻撃</span>
        <span>右クリック：スーパー</span>
      </div>
    </div>
  </div>

  <!-- ── GAME ── -->
  <div id="gameUI" style="display:none">
    <canvas id="gameCanvas"></canvas>
    <div id="hud">
      <div id="hudLeft">
        <div id="hudName"></div>
        <div id="hudHpBar"><div id="hudHpFill"></div></div>
        <div id="hudAmmo"></div>
      </div>
      <div id="hudCenter">
        <div id="hudScore"></div>
      </div>
      <div id="hudRight">
        <div id="superBtn" class="super-circle">
          <div id="superFill"></div>
          <span>SUPER</span>
        </div>
      </div>
    </div>
    <div id="killFeed"></div>
    <button id="leaveBtn">退出</button>
  </div>

  <script src="/socket.io/socket.io.js"></script>
  <script src="/js/game.js"></script>
</body>
</html>
