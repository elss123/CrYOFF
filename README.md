# CrYOFF
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Orgo Fruit Ninja</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      overflow: hidden;
      font-family: Arial, Helvetica, sans-serif;
      background: linear-gradient(to bottom, #dff6ff, #8ec5fc 55%, #5b8c5a 100%);
    }
    canvas {
      display: block;
      background: radial-gradient(circle at top, #e8fbff, #87b9ff 60%, #5f8f62 100%);
      cursor: crosshair;
    }
    .hud {
      position: fixed;
      top: 14px;
      left: 14px;
      color: white;
      font-weight: bold;
      text-shadow: 0 2px 4px rgba(0,0,0,0.55);
      font-size: 20px;
      z-index: 5;
      user-select: none;
    }
    .hud div { margin-bottom: 8px; }
    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.72);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 10;
      padding: 24px;
    }
    .card {
      width: min(760px, 92vw);
      background: #fff9ee;
      border-radius: 22px;
      padding: 28px;
      box-shadow: 0 18px 40px rgba(0,0,0,0.35);
      border: 6px solid #d8892b;
    }
    .card h1, .card h2 {
      margin-top: 0;
      color: #8b1e1e;
    }
    .fact-title {
      font-size: 28px;
      margin-bottom: 10px;
    }
    .fact-body {
      font-size: 22px;
      line-height: 1.5;
      color: #2d2d2d;
      min-height: 120px;
    }
    .small {
      color: #6b5d4d;
      font-size: 16px;
      margin-top: 14px;
    }
    .center { text-align: center; }
    button {
      border: none;
      border-radius: 12px;
      padding: 12px 18px;
      font-size: 18px;
      font-weight: bold;
      background: #ff7043;
      color: white;
      cursor: pointer;
      box-shadow: 0 6px 14px rgba(0,0,0,0.2);
      margin-top: 18px;
    }
    button:hover { filter: brightness(1.05); }
  </style>
</head>
<body>
  <div class="hud">
    <div id="score">Score: 0</div>
    <div id="lives">Lives: 3</div>
    <div id="status">Slice the fruit. Avoid the bomb!</div>
  </div>

  <canvas id="game"></canvas>

  <div class="overlay" id="startOverlay" style="display:flex;">
    <div class="card center">
      <h1>Orgo Fruit Ninja</h1>
      <p class="fact-body" style="min-height:auto; font-size:21px;">
        Slice fruit to score points. If you hit the bomb, the game pauses and shows orgo facts about TNT, dynamite, and Alfred Nobel before jumping back into the action.
      </p>
      <p class="small">Drag your mouse fast across objects to slice them.</p>
      <button id="startBtn">Start Game</button>
    </div>
  </div>

  <div class="overlay" id="factOverlay">
    <div class="card">
      <h2 class="fact-title" id="factTitle">Boom! Orgo Fact</h2>
      <div class="fact-body" id="factBody"></div>
      <div class="small" id="factProgress"></div>
      <button id="nextFactBtn">Next Fact</button>
    </div>
  </div>

  <script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');

    const scoreEl = document.getElementById('score');
    const livesEl = document.getElementById('lives');
    const statusEl = document.getElementById('status');
    const startOverlay = document.getElementById('startOverlay');
    const factOverlay = document.getElementById('factOverlay');
    const startBtn = document.getElementById('startBtn');
    const nextFactBtn = document.getElementById('nextFactBtn');
    const factTitle = document.getElementById('factTitle');
    const factBody = document.getElementById('factBody');
    const factProgress = document.getElementById('factProgress');

    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    resize();
    window.addEventListener('resize', resize);

    let score = 0;
    let lives = 3;
    let gameRunning = false;
    let pausedForFacts = false;
    let lastSpawn = 0;
    let spawnInterval = 650;
    let lastTime = 0;
    let trail = [];
    let slashEffects = [];
    let fruits = [];

    const fruitNames = ['apple', 'orange', 'watermelon', 'kiwi', 'lemon', 'plum'];
    const fruitColors = {
      apple: '#e53935',
      orange: '#fb8c00',
      watermelon: '#43a047',
      kiwi: '#7cb342',
      lemon: '#fdd835',
      plum: '#8e24aa'
    };

    const facts = [
      {
        title: 'TNT Fact',
        body: 'TNT stands for 2,4,6-trinitrotoluene. In orgo terms, it is a toluene ring with three nitro groups attached, created through electrophilic aromatic substitution reactions called nitrations.'
      },
      {
        title: 'TNT Fact',
        body: 'The methyl group on toluene is an ortho/para director, so repeated nitration helps place nitro groups at the 2, 4, and 6 positions, giving the familiar TNT structure.'
      },
      {
        title: 'Dynamite Fact',
        body: 'Dynamite is not the same thing as TNT. Alfred Nobel made dynamite by stabilizing nitroglycerin, a very shock-sensitive organic nitrate ester, with an absorbent material so it was safer to handle.'
      },
      {
        title: 'Dynamite Fact',
        body: 'Nitroglycerin contains many oxygen-rich nitrate ester groups. These allow a very fast decomposition into stable gases, which is why it can release a large amount of energy explosively.'
      },
      {
        title: 'Alfred Nobel Fact',
        body: 'Alfred Nobel was a chemist, engineer, and inventor who worked extensively with explosives. His invention of dynamite made blasting much easier to control in construction and mining.'
      },
      {
        title: 'Alfred Nobel Fact',
        body: 'Nobel later used his fortune to establish the Nobel Prizes. The chemistry prize is a fitting legacy because so much of his life revolved around chemical innovation and energetic compounds.'
      }
    ];

    let factIndex = 0;

    function resetGame() {
      score = 0;
      lives = 3;
      fruits = [];
      slashEffects = [];
      trail = [];
      updateHud();
      statusEl.textContent = 'Slice the fruit. Avoid the bomb!';
    }

    function updateHud() {
      scoreEl.textContent = `Score: ${score}`;
      livesEl.textContent = `Lives: ${lives}`;
    }

    function random(min, max) {
      return Math.random() * (max - min) + min;
    }

    function spawnObject() {
      const isBomb = Math.random() < 0.17;
      const radius = isBomb ? 26 : random(24, 36);
      const x = random(radius + 20, canvas.width - radius - 20);
      const y = canvas.height + radius + 10;
      const vx = random(-3.2, 3.2);
      const vy = random(-16, -12.3);

      const name = isBomb ? 'bomb' : fruitNames[Math.floor(Math.random() * fruitNames.length)];

      fruits.push({
        x, y, vx, vy,
        radius,
        name,
        isBomb,
        sliced: false,
        rotation: random(0, Math.PI * 2),
        rotationSpeed: random(-0.08, 0.08)
      });
    }

    function drawBackground() {
      const g = ctx.createLinearGradient(0, 0, 0, canvas.height);
      g.addColorStop(0, '#dff7ff');
      g.addColorStop(0.6, '#8eb8ff');
      g.addColorStop(1, '#5b8c5a');
      ctx.fillStyle = g;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.fillStyle = 'rgba(255,255,255,0.3)';
      for (let i = 0; i < 6; i++) {
        ctx.beginPath();
        ctx.ellipse(120 + i * 240, 100 + (i % 2) * 35, 70, 24, 0, 0, Math.PI * 2);
        ctx.fill();
      }
    }

    function drawFruit(obj) {
      ctx.save();
      ctx.translate(obj.x, obj.y);
      ctx.rotate(obj.rotation);

      if (obj.isBomb) {
        ctx.beginPath();
        ctx.fillStyle = '#2b2b2b';
        ctx.arc(0, 0, obj.radius, 0, Math.PI * 2);
        ctx.fill();
        ctx.lineWidth = 4;
        ctx.strokeStyle = '#555';
        ctx.stroke();

        ctx.fillStyle = '#f8f1d4';
        ctx.font = 'bold 26px Arial';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText('💣', 0, 2);

        ctx.strokeStyle = '#d4b15a';
        ctx.lineWidth = 5;
        ctx.beginPath();
        ctx.moveTo(0, -obj.radius + 2);
        ctx.quadraticCurveTo(6, -obj.radius - 15, 18, -obj.radius - 20);
        ctx.stroke();
      } else {
        ctx.beginPath();
        ctx.fillStyle = fruitColors[obj.name] || '#ff7043';
        ctx.arc(0, 0, obj.radius, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = 'rgba(255,255,255,0.2)';
        ctx.beginPath();
        ctx.arc(-obj.radius / 3, -obj.radius / 3, obj.radius / 3, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#2e7d32';
        ctx.fillRect(-2, -obj.radius - 7, 4, 10);
        ctx.beginPath();
        ctx.ellipse(7, -obj.radius - 4, 8, 4, 0.6, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.restore();
    }

    function drawTrail() {
      if (trail.length < 2) return;
      for (let i = 1; i < trail.length; i++) {
        const p1 = trail[i - 1];
        const p2 = trail[i];
        ctx.strokeStyle = `rgba(255,255,255,${i / trail.length})`;
        ctx.lineWidth = 6 * (i / trail.length);
        ctx.beginPath();
        ctx.moveTo(p1.x, p1.y);
        ctx.lineTo(p2.x, p2.y);
        ctx.stroke();
      }
    }

    function drawSlashEffects() {
      slashEffects.forEach((s) => {
        ctx.save();
        ctx.globalAlpha = s.life / s.maxLife;
        ctx.strokeStyle = s.color;
        ctx.lineWidth = 6;
        ctx.beginPath();
        ctx.moveTo(s.x - 26, s.y - 26);
        ctx.lineTo(s.x + 26, s.y + 26);
        ctx.stroke();
        ctx.beginPath();
        ctx.moveTo(s.x + 26, s.y - 26);
        ctx.lineTo(s.x - 26, s.y + 26);
        ctx.stroke();
        ctx.restore();
      });
    }

    function addSlashEffect(x, y, color) {
      slashEffects.push({ x, y, color, life: 16, maxLife: 16 });
    }

    function showNextFact() {
      if (factIndex >= facts.length) {
        factOverlay.style.display = 'none';
        pausedForFacts = false;
        factIndex = 0;
        statusEl.textContent = 'Back to the game. Watch out for bombs!';
        return;
      }

      const fact = facts[factIndex];
      factTitle.textContent = fact.title;
      factBody.textContent = fact.body;
      factProgress.textContent = `Fact ${factIndex + 1} of ${facts.length}`;
      nextFactBtn.textContent = factIndex === facts.length - 1 ? 'Return to Game' : 'Next Fact';
      factIndex++;
    }

    nextFactBtn.addEventListener('click', showNextFact);

    function hitBomb() {
      lives--;
      updateHud();
      pausedForFacts = true;
      factOverlay.style.display = 'flex';
      factIndex = 0;
      showNextFact();
      statusEl.textContent = 'Boom! Learn some orgo, then keep slicing.';

      if (lives <= 0) {
        setTimeout(() => {
          resetGame();
        }, 0);
      }
    }

    function gameOverCheck() {
      if (lives <= 0 && !pausedForFacts) {
        gameRunning = false;
        startOverlay.style.display = 'flex';
      }
    }

    function sliceCheck() {
      if (trail.length < 2) return;
      const recent = trail.slice(-4);

      fruits.forEach((obj) => {
        if (obj.sliced) return;
        for (const p of recent) {
          const dx = p.x - obj.x;
          const dy = p.y - obj.y;
          if (Math.hypot(dx, dy) < obj.radius + 10) {
            obj.sliced = true;
            addSlashEffect(obj.x, obj.y, obj.isBomb ? '#ff1744' : '#ffffff');
            if (obj.isBomb) {
              hitBomb();
            } else {
              score += 1;
              updateHud();
            }
            break;
          }
        }
      });
    }

    canvas.addEventListener('mousemove', (e) => {
      const rect = canvas.getBoundingClientRect();
      trail.push({ x: e.clientX - rect.left, y: e.clientY - rect.top, age: 0 });
      if (trail.length > 16) trail.shift();
      if (gameRunning && !pausedForFacts) sliceCheck();
    });

    canvas.addEventListener('mouseleave', () => {
      trail = [];
    });

    startBtn.addEventListener('click', () => {
      resetGame();
      gameRunning = true;
      pausedForFacts = false;
      startOverlay.style.display = 'none';
      factOverlay.style.display = 'none';
      lastTime = performance.now();
      lastSpawn = performance.now();
    });

    function update(delta, now) {
      if (!gameRunning || pausedForFacts) return;

      if (now - lastSpawn > spawnInterval) {
        spawnObject();
        lastSpawn = now;
        spawnInterval = Math.max(320, 650 - score * 7);
      }

      const gravity = 0.38;

      fruits.forEach((obj) => {
        obj.x += obj.vx;
        obj.y += obj.vy;
        obj.vy += gravity;
        obj.rotation += obj.rotationSpeed;
      });

      fruits = fruits.filter((obj) => {
        if (obj.y - obj.radius > canvas.height + 40) {
          if (!obj.sliced && !obj.isBomb) {
            lives--;
            updateHud();
          }
          return false;
        }
        return !obj.sliced || obj.isBomb;
      });

      slashEffects.forEach((s) => s.life--);
      slashEffects = slashEffects.filter((s) => s.life > 0);

      trail.forEach((p) => p.age++);
      trail = trail.filter((p) => p.age < 10);

      if (lives <= 0) {
        gameRunning = false;
        startOverlay.style.display = 'flex';
        startBtn.textContent = 'Play Again';
        statusEl.textContent = 'Game over. Start again!';
      }
    }

    function render() {
      drawBackground();
      fruits.forEach(drawFruit);
      drawSlashEffects();
      drawTrail();
    }

    function loop(now) {
      const delta = now - lastTime;
      lastTime = now;
      update(delta, now);
      render();
      requestAnimationFrame(loop);
    }

    requestAnimationFrame(loop);
  </script>
</body>
</html>


