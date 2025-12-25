<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>لعبة بسيطة شبيهة بتيتريس</title>
  <style>
    :root {
      --bg: #0f1220;
      --panel: #1b2038;
      --accent: #6dd3ff;
      --text: #e9eef7;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, "Noto Naskh Arabic", Arial, sans-serif;
      background: radial-gradient(1200px 600px at 70% -100px, #20284a 0%, var(--bg) 55%);
      color: var(--text);
      display: grid;
      min-height: 100dvh;
      place-items: center;
    }
    .wrap {
      display: grid;
      grid-template-columns: 320px 220px;
      gap: 16px;
      padding: 16px;
      width: min(92vw, 560px);
    }
    .card {
      background: linear-gradient(180deg, #1d2442 0%, var(--panel) 100%);
      border: 1px solid #2c3561;
      border-radius: 14px;
      box-shadow: 0 8px 30px rgba(0,0,0,0.35), inset 0 1px 0 rgba(255,255,255,0.06);
      overflow: hidden;
    }
    header {
      grid-column: 1 / -1;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 18px;
      border-bottom: 1px solid #2b325a;
      background: linear-gradient(180deg, #21284b 0%, #1b2038 80%);
      border-radius: 14px;
    }
    header h1 {
      font-size: 18px;
      margin: 0;
      letter-spacing: 0.2px;
    }
    header .btns { display: flex; gap: 8px; }
    button {
      appearance: none;
      border: 1px solid #355a78;
      background: linear-gradient(180deg, #2b4b76 0%, #213a5a 100%);
      color: #eaf6ff;
      padding: 8px 12px;
      border-radius: 10px;
      font-weight: 600;
      cursor: pointer;
      transition: transform .05s ease, box-shadow .2s ease, background .2s ease;
    }
    button:hover { box-shadow: 0 6px 16px rgba(109,211,255,0.25); }
    button:active { transform: translateY(1px) scale(0.99); }
    .game {
      display: grid;
      place-items: center;
      padding: 10px;
    }
    canvas {
      background: #0a0d1a;
      border: 1px solid #2c3561;
      border-radius: 12px;
      box-shadow: inset 0 0 0 1px rgba(255,255,255,0.04);
    }
    .side {
      display: grid;
      gap: 12px;
      padding: 12px;
    }
    .panel {
      padding: 10px;
      background: rgba(10,13,26,0.6);
      border: 1px solid #2c3561;
      border-radius: 10px;
    }
    .panel h2 {
      font-size: 14px;
      margin: 0 0 8px 0;
      color: #a9c7de;
      letter-spacing: 0.3px;
    }
    .stats {
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 6px 10px;
      font-size: 14px;
    }
    .legend {
      display: grid;
      gap: 6px;
      font-size: 13px;
      color: #cfe7f6;
    }
    .footer {
      grid-column: 1 / -1;
      font-size: 12px;
      color: #a8b6c8;
      text-align: center;
      opacity: 0.9;
    }
    .accent { color: var(--accent); }
    @media (max-width: 560px) {
      .wrap { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header class="card">
      <h1>لعبة شبيهة بتيتريس</h1>
      <div class="btns">
        <button id="startBtn">بدء</button>
        <button id="pauseBtn">إيقاف مؤقت</button>
        <button id="resetBtn">إعادة</button>
      </div>
    </header>

    <div class="card game">
      <canvas id="board" width="300" height="600" aria-label="لوحة اللعب"></canvas>
    </div>

    <aside class="card side">
      <div class="panel">
        <h2>الحالة</h2>
        <div class="stats">
          <span>النقاط</span><strong id="score">0</strong>
          <span>المستوى</span><strong id="level">1</strong>
          <span>الخطوط</span><strong id="lines">0</strong>
        </div>
      </div>
      <div class="panel">
        <h2>التحكم</h2>
        <div class="legend">
          <div>— <span class="accent">الأسهم</span>: يسار/يمين/أسفل</div>
          <div>— <span class="accent">س</span>: تدوير يسار</div>
          <div>— <span class="accent">د</span>: تدوير يمين</div>
          <div>— <span class="accent">مسافة</span>: إسقاط فوري</div>
          <div>— <span class="accent">P</span>: إيقاف مؤقت</div>
        </div>
      </div>
      <div class="panel">
        <h2>ملاحظات</h2>
        <p>اللعبة تعمل محلياً بدون خادم. يمكنك نشرها على أي استضافة ثابتة.</p>
      </div>
    </aside>

    <div class="footer">
      صنع بحب لجافاسكريبت — نسخة بسيطة للتعلّم
    </div>
  </div>

  <script>
    // إعدادات عامة
    const COLS = 10;
    const ROWS = 20;
    const TILE = 30; // حجم المربعات بالبكسل
    const board = document.getElementById('board');
    const ctx = board.getContext('2d');

    // عناصر واجهة
    const scoreEl = document.getElementById('score');
    const levelEl = document.getElementById('level');
    const linesEl = document.getElementById('lines');
    const startBtn = document.getElementById('startBtn');
    const pauseBtn = document.getElementById('pauseBtn');
    const resetBtn = document.getElementById('resetBtn');

    // الألوان للأشكال
    const COLORS = {
      I: '#6dd3ff',
      O: '#f7d36d',
      T: '#c28dfc',
      S: '#76e0a7',
      Z: '#ff8c7a',
      J: '#7fb3ff',
      L: '#ffb86b',
      GHOST: 'rgba(255,255,255,0.25)'
    };

    // مصفوفات الأشكال
    const SHAPES = {
      I: [
        [0,0,0,0],
        [1,1,1,1],
        [0,0,0,0],
        [0,0,0,0],
      ],
      O: [
        [1,1],
        [1,1],
      ],
      T: [
        [0,1,0],
        [1,1,1],
        [0,0,0],
      ],
      S: [
        [0,1,1],
        [1,1,0],
        [0,0,0],
      ],
      Z: [
        [1,1,0],
        [0,1,1],
        [0,0,0],
      ],
      J: [
        [1,0,0],
        [1,1,1],
        [0,0,0],
      ],
      L: [
        [0,0,1],
        [1,1,1],
        [0,0,0],
      ],
    };

    const TYPES = Object.keys(SHAPES);

    // حالة اللعبة
    let grid = createGrid(ROWS, COLS);
    let current = null;
    let nextQueue = [];
    let dropCounter = 0;
    let dropInterval = 800; // ms — يتغير مع المستوى
    let lastTime = 0;
    let running = false;
    let paused = false;
    let score = 0;
    let level = 1;
    let clearedLines = 0;

    // أدوات مساعدة
    function createGrid(r, c) {
      return Array.from({ length: r }, () => Array(c).fill(null));
    }
    function copyMatrix(m) {
      return m.map(row => [...row]);
    }
    function rotateMatrixLeft(m) {
      const h = m.length, w = m[0].length;
      const res = Array.from({ length: w }, () => Array(h).fill(0));
      for (let y=0; y<h; y++) for (let x=0; x<w; x++) res[w-1-x][y] = m[y][x];
      return res;
    }
    function rotateMatrixRight(m) {
      const h = m.length, w = m[0].length;
      const res = Array.from({ length: w }, () => Array(h).fill(0));
      for (let y=0; y<h; y++) for (let x=0; x<w; x++) res[x][h-1-y] = m[y][x];
      return res;
    }
    function randomBag() {
      const bag = [...TYPES];
      for (let i = bag.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [bag[i], bag[j]] = [bag[j], bag[i]];
      }
      return bag;
    }
    function spawnPiece() {
      if (nextQueue.length < 3) nextQueue.push(...randomBag());
      const type = nextQueue.shift();
      const shape = copyMatrix(SHAPES[type]);
      const color = COLORS[type];
      const piece = {
        type,
        shape,
        color,
        x: Math.floor((COLS - shape[0].length) / 2),
        y: -getTopOffset(shape),
      };
      current = piece;
      if (collides(grid, current)) {
        // نهاية اللعبة
        running = false;
        paused = false;
        showGameOver();
      }
    }
    function getTopOffset(shape) {
      for (let y = 0; y < shape.length; y++) {
        if (shape[y].some(v => v)) return y;
      }
      return 0;
    }
    function collides(g, p) {
      const h = p.shape.length, w = p.shape[0].length;
      for (let y=0; y<h; y++) {
        for (let x=0; x<w; x++) {
          if (!p.shape[y][x]) continue;
          const nx = p.x + x;
          const ny = p.y + y;
          if (ny >= ROWS || nx < 0 || nx >= COLS) return true;
          if (ny >= 0 && g[ny][nx]) return true;
        }
      }
      return false;
    }
    function mergePiece() {
      const { shape, x, y, color } = current;
      for (let ry=0; ry<shape.length; ry++) {
        for (let rx=0; rx<shape[0].length; rx++) {
          if (shape[ry][rx] && y+ry >= 0) {
            grid[y+ry][x+rx] = color;
          }
        }
      }
    }
    function clearLines() {
      let count = 0;
      for (let y = ROWS - 1; y >= 0; y--) {
        if (grid[y].every(cell => cell)) {
          grid.splice(y, 1);
          grid.unshift(Array(COLS).fill(null));
          count++;
          y++;
        }
      }
      if (count > 0) {
        // نقاط وفق عدد الخطوط (قاعدة بسيطة)
        const base = 100;
        score += base * count * level;
        clearedLines += count;
        // ترقية مستوى كل 10 خطوط
        const newLevel = Math.floor(clearedLines / 10) + 1;
        if (newLevel !== level) {
          level = newLevel;
          dropInterval = Math.max(120, 800 - (level - 1) * 80);
        }
        updateStats();
      }
    }
    function updateStats() {
      scoreEl.textContent = score;
      levelEl.textContent = level;
      linesEl.textContent = clearedLines;
    }

    // رسم اللوحة
    function drawCell(x, y, color) {
      ctx.fillStyle = color;
      ctx.fillRect(x * TILE, y * TILE, TILE, TILE);
      // حواف لطيفة
      ctx.strokeStyle = 'rgba(255,255,255,0.08)';
      ctx.lineWidth = 1;
      ctx.strokeRect(x * TILE, y * TILE, TILE, TILE);
      // لمعة خفيفة
      ctx.fillStyle = 'rgba(255,255,255,0.06)';
      ctx.fillRect(x * TILE, y * TILE, TILE, TILE * 0.25);
    }
    function drawBoard() {
      ctx.clearRect(0, 0, board.width, board.height);
      // خلفية شبكة
      ctx.save();
      ctx.strokeStyle = 'rgba(255,255,255,0.05)';
      for (let x=1; x<COLS; x++) {
        ctx.beginPath();
        ctx.moveTo(x*TILE, 0);
        ctx.lineTo(x*TILE, ROWS*TILE);
        ctx.stroke();
      }
      for (let y=1; y<ROWS; y++) {
        ctx.beginPath();
        ctx.moveTo(0, y*TILE);
        ctx.lineTo(COLS*TILE, y*TILE);
        ctx.stroke();
      }
      ctx.restore();

      // مربعات مثبتة
      for (let y=0; y<ROWS; y++) {
        for (let x=0; x<COLS; x++) {
          const cell = grid[y][x];
          if (cell) drawCell(x, y, cell);
        }
      }

      // الشبح (مكان الإسقاط)
      if (current) {
        const ghost = { ...current, y: current.y };
        while (!collides(grid, { ...ghost, y: ghost.y + 1 })) {
          ghost.y++;
        }
        drawPiece(ghost, COLORS.GHOST);
      }

      // القطعة الحالية
      if (current) drawPiece(current, current.color);
    }
    function drawPiece(p, colorOverride=null) {
      const color = colorOverride || p.color;
      for (let y=0; y<p.shape.length; y++) {
        for (let x=0; x<p.shape[0].length; x++) {
          if (p.shape[y][x]) {
            const px = p.x + x;
            const py = p.y + y;
            if (py >= 0) drawCell(px, py, color);
          }
        }
      }
    }

    // الحلقة الزمنية
    function update(time = 0) {
      if (!running || paused) return;
      const delta = time - lastTime;
      lastTime = time;
      dropCounter += delta;
      if (dropCounter > dropInterval) {
        dropCounter = 0;
        softDrop();
      }
      drawBoard();
      requestAnimationFrame(update);
    }

    // حركات
    function softDrop() {
      if (!current) return;
      const candidate = { ...current, y: current.y + 1 };
      if (!collides(grid, candidate)) {
        current.y++;
      } else {
        mergePiece();
        clearLines();
        spawnPiece();
      }
    }
    function hardDrop() {
      if (!current) return;
      while (!collides(grid, { ...current, y: current.y + 1 })) {
        current.y++;
      }
      mergePiece();
      clearLines();
      spawnPiece();
      dropCounter = 0;
    }
    function move(dir) {
      if (!current) return;
      const candidate = { ...current, x: current.x + dir };
      if (!collides(grid, candidate)) current.x += dir;
    }
    function rotateLeft() {
      if (!current) return;
      const rotated = rotateMatrixLeft(current.shape);
      const candidate = { ...current, shape: rotated };
      if (!collides(grid, candidate)) {
        current.shape = rotated;
      } else {
        // جدار خفيف: حاول الانزياح
        for (const kick of [-1, 1, -2, 2]) {
          const kicked = { ...candidate, x: current.x + kick };
          if (!collides(grid, kicked)) {
            current.x += kick;
            current.shape = rotated;
            return;
          }
        }
      }
    }
    function rotateRight() {
      if (!current) return;
      const rotated = rotateMatrixRight(current.shape);
      const candidate = { ...current, shape: rotated };
      if (!collides(grid, candidate)) {
        current.shape = rotated;
      } else {
        for (const kick of [-1, 1, -2, 2]) {
          const kicked = { ...candidate, x: current.x + kick };
          if (!collides(grid, kicked)) {
            current.x += kick;
            current.shape = rotated;
            return;
          }
        }
      }
    }

    // إدارة اللعبة
    function resetGame() {
      grid = createGrid(ROWS, COLS);
      current = null;
      nextQueue = [];
      dropCounter = 0;
      lastTime = 0;
      score = 0;
      level = 1;
      clearedLines = 0;
      dropInterval = 800;
      updateStats();
      ctx.clearRect(0,0,board.width,board.height);
      drawBoard();
    }
    function startGame() {
      if (running) return;
      resetGame();
      running = true;
      paused = false;
      spawnPiece();
      requestAnimationFrame(update);
    }
    function pauseGame(toggle = true) {
      if (!running) return;
      paused = toggle ? !paused : true;
      if (!paused) requestAnimationFrame(update);
    }
    function showGameOver() {
      drawBoard();
      ctx.save();
      ctx.fillStyle = 'rgba(0,0,0,0.6)';
      ctx.fillRect(0, 0, board.width, board.height);
      ctx.fillStyle = '#ffffff';
      ctx.textAlign = 'center';
      ctx.font = 'bold 24px system-ui';
      ctx.fillText('انتهت اللعبة', board.width/2, board.height/2 - 10);
      ctx.font = '14px system-ui';
      ctx.fillText('اضغط "إعادة" للمحاولة مرة أخرى', board.width/2, board.height/2 + 20);
      ctx.restore();
    }

    // مفاتيح التحكم
    window.addEventListener('keydown', (e) => {
      if (!running) return;
      if (e.code === 'ArrowLeft') { e.preventDefault(); move(-1); drawBoard(); }
      else if (e.code === 'ArrowRight') { e.preventDefault(); move(1); drawBoard(); }
      else if (e.code === 'ArrowDown') { e.preventDefault(); softDrop(); drawBoard(); }
      else if (e.code === 'KeyS') { e.preventDefault(); rotateLeft(); drawBoard(); }
      else if (e.code === 'KeyD') { e.preventDefault(); rotateRight(); drawBoard(); }
      else if (e.code === 'Space') { e.preventDefault(); hardDrop(); drawBoard(); }
      else if (e.code === 'KeyP') { e.preventDefault(); pauseGame(true); }
    });

    // أزرار
    startBtn.addEventListener('click', startGame);
    pauseBtn.addEventListener('click', () => pauseGame(true));
    resetBtn.addEventListener('click', () => { resetGame(); });

    // رسم أولي
    drawBoard();
  </script>
</body>
</html>
