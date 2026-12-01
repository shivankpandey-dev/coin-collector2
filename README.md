
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
    <meta name="theme-color" content="#0f172a" />
    <title>Coin Collector</title>
    <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ccircle cx='50' cy='50' r='44' fill='%23fbbf24' stroke='%23f59e0b' stroke-width='8'/%3E%3C/svg%3E" />
    <style>
/* style.css — page ka design. Game canvas screen ke beech me fit hota hai. */

html,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  background: #0f172a;
  overflow: hidden;
  overscroll-behavior: none; /* phone me pull-to-refresh band */
  touch-action: none;        /* game ke upar scroll/zoom band */
  -webkit-user-select: none;
  user-select: none;
  -webkit-touch-callout: none;
  -webkit-tap-highlight-color: transparent;
}

#game {
  width: 100vw;
  height: 100vh;
  height: 100dvh; /* phone ki address bar ke hisaab se */
  display: flex;
  align-items: center;
  justify-content: center;
}

canvas {
  display: block;
  touch-action: none;
}
    </style>
  </head>
  <body>
    <div id="game"></div>
    <noscript>Game chalane ke liye JavaScript ON karo.</noscript>

    <!-- Phaser game engine (internet se load hota hai). Pehla fail ho to doosra try hota hai. -->
    <script src="https://cdn.jsdelivr.net/npm/phaser@3.90.0/dist/phaser.min.js"></script>
    <script>
      window.Phaser || document.write('<script src="https://unpkg.com/phaser@3.90.0/dist/phaser.min.js"><\/script>');
    </script>

    <script>
(function () {
  'use strict';

  if (typeof Phaser === 'undefined') {
    document.getElementById('game').innerHTML =
      '<p style="color:#fff;font:20px sans-serif;padding:24px;text-align:center">Phaser load nahi hua.<br>Internet check karo aur page refresh karo.</p>';
    return;
  }

// ==================== config ====================
// config.js — game ki saari settings ek jagah.
// Yahan ke numbers badalkar game ko easy ya hard bana sakte ho.

const GAME = {
  WIDTH: 540,         // game ki internal width  (phone jaisa 9:16 portrait)
  HEIGHT: 960,        // game ki internal height
  LIVES: 3,           // shuru me kitni jaan (lives)
  PLAYER_SPEED: 700,  // player ki max speed (pixels per second)
  COIN_POINTS: 10,    // ek coin ke points
  GROUND_HEIGHT: 70,  // neeche ground strip ki height
};

const COLORS = {
  green: 0x22c55e,
  slate: 0x334155,
  red: 0xef4444,
  gold: 0xfbbf24,
};

// System fonts use kar rahe hain -> koi font file download nahi karni padti.
const FONT =
  'system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif';

// ==================== storage ====================
// storage.js — high score aur sound setting phone/browser me save karta hai.
// localStorage kabhi kabhi block hota hai (private mode), isliye try/catch lagaya hai.

const PREFIX = 'coin-collector:';

function read(key, fallback) {
  try {
    const raw = localStorage.getItem(PREFIX + key);
    return raw === null ? fallback : JSON.parse(raw);
  } catch {
    return fallback;
  }
}

function write(key, value) {
  try {
    localStorage.setItem(PREFIX + key, JSON.stringify(value));
  } catch {
    /* save nahi hua to koi baat nahi, game chalta rahega */
  }
}

const storage = {
  getBest: () => Number(read('best', 0)) || 0,
  setBest: (value) => write('best', value),
  isSoundOn: () => read('sound', true) !== false,
  setSound: (value) => write('sound', value),
};

// ==================== audio ====================
// audio.js — sound effects bina kisi mp3 file ke (browser ke WebAudio se beeps).
// Browser rule: sound tab hi chalta hai jab user ne pehle screen tap kiya ho.


let ctx = null;
let enabled = storage.isSoundOn();

function getContext() {
  if (!ctx) {
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if (!AudioCtx) return null;
    ctx = new AudioCtx();
  }
  if (ctx.state === 'suspended') ctx.resume();
  return ctx;
}

function tone({ freq = 440, to = null, duration = 0.15, type = 'sine', volume = 0.15, delay = 0 }) {
  if (!enabled) return;
  const ac = getContext();
  if (!ac) return;

  const start = ac.currentTime + delay;
  const osc = ac.createOscillator();
  const gain = ac.createGain();

  osc.type = type;
  osc.frequency.setValueAtTime(freq, start);
  if (to) osc.frequency.exponentialRampToValueAtTime(to, start + duration);

  gain.gain.setValueAtTime(volume, start);
  gain.gain.exponentialRampToValueAtTime(0.0001, start + duration);

  osc.connect(gain);
  gain.connect(ac.destination);
  osc.start(start);
  osc.stop(start + duration + 0.02);
}

const sfx = {
  isOn: () => enabled,

  toggle() {
    enabled = !enabled;
    storage.setSound(enabled);
    if (enabled) sfx.click();
    return enabled;
  },

  click() {
    tone({ freq: 600, to: 800, duration: 0.08, type: 'square', volume: 0.06 });
  },

  coin() {
    tone({ freq: 880, duration: 0.08, type: 'triangle' });
    tone({ freq: 1320, duration: 0.12, type: 'triangle', delay: 0.07 });
  },

  hit() {
    tone({ freq: 200, to: 60, duration: 0.3, type: 'sawtooth', volume: 0.18 });
  },

  levelUp() {
    [523, 659, 784, 1047].forEach((freq, i) =>
      tone({ freq, duration: 0.12, type: 'square', volume: 0.07, delay: i * 0.09 })
    );
  },

  gameOver() {
    [392, 330, 262, 196].forEach((freq, i) =>
      tone({ freq, duration: 0.25, type: 'triangle', volume: 0.15, delay: i * 0.18 })
    );
  },
};

// ==================== ui ====================
// ui.js — reusable UI helpers. Abhi sirf ek: createButton().


/**
* Rounded button banata hai jo touch aur mouse dono par chalta hai.
* Returns: container (isme btn.setLabel('naya text') bhi hai)
*/
function createButton(scene, x, y, width, height, label, onClick, options = {}) {
  const color = options.color ?? COLORS.green;
  const fontSize = options.fontSize ?? 30;

  const g = scene.add.graphics();
  g.fillStyle(0x000000, 0.3);
  g.fillRoundedRect(-width / 2, -height / 2 + 6, width, height, 20); // shadow
  g.fillStyle(color, 1);
  g.fillRoundedRect(-width / 2, -height / 2, width, height, 20);
  g.lineStyle(4, 0xffffff, 0.85);
  g.strokeRoundedRect(-width / 2, -height / 2, width, height, 20);

  const text = scene.add
    .text(0, 0, label, {
      fontFamily: FONT,
      fontSize: `${fontSize}px`,
      fontStyle: 'bold',
      color: '#ffffff',
    })
    .setOrigin(0.5);

  const button = scene.add.container(x, y, [g, text]);
  button.setSize(width, height);
  button.setInteractive({ useHandCursor: true });

  button.on('pointerdown', () => button.setScale(0.95));
  button.on('pointerout', () => button.setScale(1));
  button.on('pointerup', () => {
    button.setScale(1);
    sfx.click();
    onClick();
  });

  button.setLabel = (newText) => text.setText(newText);
  return button;
}

// ==================== levels ====================
// Levels ka data (pehle levels.json me tha)
const levels = [
  { "level": 1, "scoreNeeded": 0,    "fallSpeed": 230, "spawnDelay": 900, "bombChance": 0.18 },
  { "level": 2, "scoreNeeded": 100,  "fallSpeed": 270, "spawnDelay": 840, "bombChance": 0.22 },
  { "level": 3, "scoreNeeded": 250,  "fallSpeed": 310, "spawnDelay": 780, "bombChance": 0.26 },
  { "level": 4, "scoreNeeded": 450,  "fallSpeed": 350, "spawnDelay": 720, "bombChance": 0.30 },
  { "level": 5, "scoreNeeded": 700,  "fallSpeed": 395, "spawnDelay": 660, "bombChance": 0.33 },
  { "level": 6, "scoreNeeded": 1000, "fallSpeed": 440, "spawnDelay": 610, "bombChance": 0.36 },
  { "level": 7, "scoreNeeded": 1400, "fallSpeed": 485, "spawnDelay": 560, "bombChance": 0.38 },
  { "level": 8, "scoreNeeded": 1900, "fallSpeed": 530, "spawnDelay": 520, "bombChance": 0.40 }
];

// ==================== BootScene ====================
// BootScene.js — game ke saare graphics (player, coin, bomb, background) code se
// banata hai, phir Menu par bhej deta hai. Isliye koi image file zaroori nahi.


class BootScene extends Phaser.Scene {
  constructor() {
    super('Boot');
  }

  create() {
    this.makeBackground();
    this.makePlayer();
    this.makeCoin();
    this.makeBomb();
    this.makeSpark();
    this.scene.start('Menu');
  }

  // Khali drawing board (Graphics) jo screen par nahi dikhta
  gfx() {
    return this.make.graphics({ x: 0, y: 0, add: false });
  }

  makeBackground() {
    const { WIDTH: W, HEIGHT: H } = GAME;
    const g = this.gfx();

    // Upar gehra neela -> neeche halka neela (gradient, patti-patti karke)
    const top = [15, 23, 42];
    const bottom = [29, 78, 216];
    for (let y = 0; y < H; y += 4) {
      const t = y / H;
      const r = Math.round(top[0] + (bottom[0] - top[0]) * t);
      const gr = Math.round(top[1] + (bottom[1] - top[1]) * t);
      const b = Math.round(top[2] + (bottom[2] - top[2]) * t);
      g.fillStyle((r << 16) | (gr << 8) | b, 1);
      g.fillRect(0, y, W, 4);
    }

    // Chhote sitare
    for (let i = 0; i < 45; i++) {
      g.fillStyle(0xffffff, Phaser.Math.FloatBetween(0.15, 0.5));
      g.fillCircle(
        Phaser.Math.Between(0, W),
        Phaser.Math.Between(0, H),
        Phaser.Math.FloatBetween(1, 2.8)
      );
    }

    g.generateTexture('bg', W, H);
    g.destroy();
  }

  makePlayer() {
    const g = this.gfx();
    g.fillStyle(0x38bdf8, 1);
    g.fillRoundedRect(0, 6, 96, 60, 18); // body
    g.fillStyle(0xffffff, 1);
    g.fillCircle(33, 32, 10); // aankhein
    g.fillCircle(63, 32, 10);
    g.fillStyle(0x0f172a, 1);
    g.fillCircle(36, 34, 4.5); // pupils
    g.fillCircle(66, 34, 4.5);
    g.lineStyle(4, 0x0f172a, 1); // muskaan
    g.beginPath();
    g.arc(48, 42, 10, 0.2, Math.PI - 0.2, false);
    g.strokePath();
    g.generateTexture('player', 96, 66);
    g.destroy();
  }

  makeCoin() {
    const g = this.gfx();
    g.fillStyle(0xd97706, 1);
    g.fillCircle(22, 22, 21);
    g.fillStyle(0xfbbf24, 1);
    g.fillCircle(22, 22, 17);
    g.lineStyle(3, 0xfef3c7, 0.9);
    g.strokeCircle(22, 22, 11);
    g.fillStyle(0xffffff, 0.7);
    g.fillCircle(14, 14, 4);
    g.generateTexture('coin', 44, 44);
    g.destroy();
  }

  makeBomb() {
    const g = this.gfx();
    g.fillStyle(0x111827, 1);
    g.fillCircle(27, 30, 20);
    g.lineStyle(4, 0xef4444, 1);
    g.strokeCircle(27, 30, 20);
    g.fillStyle(0xffffff, 0.25);
    g.fillCircle(19, 23, 5);
    g.lineStyle(4, 0x9ca3af, 1); // fuse (batti)
    g.beginPath();
    g.moveTo(36, 13);
    g.lineTo(43, 6);
    g.strokePath();
    g.fillStyle(0xfacc15, 1); // chingari
    g.fillCircle(45, 5, 5);
    g.generateTexture('bomb', 54, 54);
    g.destroy();
  }

  makeSpark() {
    const g = this.gfx();
    g.fillStyle(0xffffff, 1);
    g.fillCircle(6, 6, 6);
    g.generateTexture('spark', 12, 12);
    g.destroy();
  }
}

// ==================== MenuScene ====================
// MenuScene.js — Main menu: title, Play button, best score, sound ON/OFF.


class MenuScene extends Phaser.Scene {
  constructor() {
    super('Menu');
  }

  create() {
    const { WIDTH: W, HEIGHT: H } = GAME;

    this.add.image(W / 2, H / 2, 'bg');
    this.addFallingCoins();

    // Title (upar-neeche halka sa hilta hai)
    const title = this.add
      .text(W / 2, 230, 'COIN', {
        fontFamily: FONT,
        fontSize: '110px',
        fontStyle: 'bold',
        color: '#fbbf24',
        stroke: '#92400e',
        strokeThickness: 12,
      })
      .setOrigin(0.5);

    const subtitle = this.add
      .text(W / 2, 340, 'COLLECTOR', {
        fontFamily: FONT,
        fontSize: '66px',
        fontStyle: 'bold',
        color: '#ffffff',
        stroke: '#0f172a',
        strokeThickness: 10,
      })
      .setOrigin(0.5);

    this.tweens.add({
      targets: [title, subtitle],
      y: '+=14',
      duration: 1200,
      yoyo: true,
      repeat: -1,
      ease: 'Sine.easeInOut',
    });

    this.add
      .text(W / 2, 440, `Best: ${storage.getBest()}`, {
        fontFamily: FONT,
        fontSize: '38px',
        fontStyle: 'bold',
        color: '#fde68a',
        stroke: '#0f172a',
        strokeThickness: 6,
      })
      .setOrigin(0.5);

    createButton(this, W / 2, 570, 340, 100, 'PLAY', () => this.startGame(), {
      fontSize: 44,
    });

    this.soundButton = createButton(
      this,
      W / 2,
      700,
      340,
      78,
      this.soundLabel(),
      () => {
        sfx.toggle();
        this.soundButton.setLabel(this.soundLabel());
      },
      { color: COLORS.slate, fontSize: 28 }
    );

    this.add
      .text(
        W / 2,
        840,
        'Touch & drag to move\nKeyboard: Arrow keys or A / D\nCatch coins  -  Dodge bombs!',
        {
          fontFamily: FONT,
          fontSize: '26px',
          color: '#cbd5e1',
          align: 'center',
          lineSpacing: 8,
        }
      )
      .setOrigin(0.5);

    // Keyboard shortcut: Space ya Enter se bhi game shuru
    this.input.keyboard.once('keydown-SPACE', () => this.startGame());
    this.input.keyboard.once('keydown-ENTER', () => this.startGame());
  }

  soundLabel() {
    return sfx.isOn() ? 'Sound: ON' : 'Sound: OFF';
  }

  startGame() {
    this.scene.start('Game');
  }

  // Menu ke peeche gir te hue halke coins (sirf sajawat)
  addFallingCoins() {
    const { WIDTH: W, HEIGHT: H } = GAME;
    for (let i = 0; i < 8; i++) {
      const coin = this.add
        .image(Phaser.Math.Between(30, W - 30), Phaser.Math.Between(-600, 0), 'coin')
        .setAlpha(0.5)
        .setScale(Phaser.Math.FloatBetween(0.6, 1.1));

      this.tweens.add({
        targets: coin,
        y: H + 60,
        duration: Phaser.Math.Between(5000, 9000),
        delay: Phaser.Math.Between(0, 3000),
        repeat: -1,
        onRepeat: () => {
          coin.x = Phaser.Math.Between(30, W - 30);
        },
      });
    }
  }
}

// ==================== GameScene ====================
// GameScene.js — asli game: player, coins, bombs, score, lives, levels.


class GameScene extends Phaser.Scene {
  constructor() {
    super('Game');
  }

  // create() har naye game ki shuruaat me ek baar chalta hai
  create() {
    const { WIDTH: W, HEIGHT: H, GROUND_HEIGHT: G } = GAME;

    // ---- Game state (har baar naye sire se) ----
    this.score = 0;
    this.lives = GAME.LIVES;
    this.levelIndex = 0;
    this.isOver = false;
    this.invincibleUntil = 0;
    this.spawner = null;

    // ---- Background + ground ----
    this.add.image(W / 2, H / 2, 'bg');
    this.add
      .rectangle(W / 2, H - G / 2, W, G, 0x0b1220)
      .setStrokeStyle(4, 0x38bdf8, 0.6)
      .setDepth(1);

    // ---- Player ----
    this.player = this.physics.add.image(W / 2, H - G - 36, 'player');
    this.player.setCollideWorldBounds(true).setDepth(2);
    this.player.body.setSize(84, 52).setOffset(6, 12); // thoda chhota hitbox = fair game

    // ---- Coins aur bombs ke groups ----
    this.coins = this.physics.add.group();
    this.bombs = this.physics.add.group();
    this.physics.add.overlap(this.player, this.coins, this.collectCoin, null, this);
    this.physics.add.overlap(this.player, this.bombs, this.hitBomb, null, this);

    // ---- Keyboard controls ----
    this.cursors = this.input.keyboard.createCursorKeys();
    this.keyA = this.input.keyboard.addKey('A');
    this.keyD = this.input.keyboard.addKey('D');

    // ---- HUD (score, level, lives) ----
    const hud = {
      fontFamily: FONT,
      fontStyle: 'bold',
      color: '#ffffff',
      stroke: '#0f172a',
      strokeThickness: 6,
    };
    this.scoreText = this.add.text(24, 20, 'Score: 0', { ...hud, fontSize: '38px' }).setDepth(10);
    this.levelText = this.add
      .text(24, 70, 'Level 1', { ...hud, fontSize: '26px', color: '#fbbf24' })
      .setDepth(10);

    this.hearts = [];
    for (let i = 0; i < GAME.LIVES; i++) {
      const heart = this.add
        .text(W - 24 - i * 46, 18, '♥', { ...hud, fontSize: '42px', color: '#ef4444' })
        .setOrigin(1, 0)
        .setDepth(10);
      this.hearts.push(heart);
    }

    // ---- Shuruat ka hint (apne aap gayab ho jata hai) ----
    const hint = this.add
      .text(W / 2, 560, 'Touch & drag to move', { ...hud, fontSize: '34px' })
      .setOrigin(0.5)
      .setDepth(10);
    this.tweens.add({
      targets: hint,
      alpha: 0,
      delay: 1800,
      duration: 600,
      onComplete: () => hint.destroy(),
    });

    this.restartSpawner();
  }

  // update() har frame (lagbhag 60 baar/second) chalta hai
  update() {
    if (this.isOver) return;
    this.movePlayer();
    this.removeOffscreen(this.coins);
    this.removeOffscreen(this.bombs);
  }

  // ---------------- Movement ----------------
  movePlayer() {
    const p = this.player;
    const speed = GAME.PLAYER_SPEED;
    const left = this.cursors.left.isDown || this.keyA.isDown;
    const right = this.cursors.right.isDown || this.keyD.isDown;
    const pointer = this.input.activePointer;

    if (left && !right) {
      p.setVelocityX(-speed);
    } else if (right && !left) {
      p.setVelocityX(speed);
    } else if (pointer.isDown) {
      // Touch/mouse: ungli jahan hai, player wahan ki taraf jata hai
      const dx = pointer.x - p.x;
      p.setVelocityX(
        Math.abs(dx) < 8 ? 0 : Phaser.Math.Clamp(dx * 10, -speed * 1.4, speed * 1.4)
      );
    } else {
      p.setVelocityX(0);
    }

    // Chalte waqt halka sa jhukta hai (sirf look ke liye)
    p.setAngle(Phaser.Math.Clamp(p.body.velocity.x * 0.02, -12, 12));
  }

  // ---------------- Spawning ----------------
  currentLevel() {
    return levels[this.levelIndex];
  }

  levelIndexFor(score) {
    let index = 0;
    levels.forEach((lvl, i) => {
      if (score >= lvl.scoreNeeded) index = i;
    });
    return index;
  }

  restartSpawner() {
    if (this.spawner) this.spawner.remove(false);
    this.spawner = this.time.addEvent({
      delay: this.currentLevel().spawnDelay,
      loop: true,
      callback: this.spawnItem,
      callbackScope: this,
    });
  }

  spawnItem() {
    if (this.isOver) return;

    const lvl = this.currentLevel();
    const x = Phaser.Math.Between(40, GAME.WIDTH - 40);
    const speed = lvl.fallSpeed * Phaser.Math.FloatBetween(0.9, 1.2);
    const isBomb = Math.random() < lvl.bombChance;

    if (isBomb) {
      const bomb = this.bombs.create(x, -40, 'bomb');
      bomb.setVelocityY(speed);
      bomb.setAngularVelocity(Phaser.Math.Between(-140, 140));
      bomb.body.setCircle(18, 9, 12);
    } else {
      const coin = this.coins.create(x, -40, 'coin');
      coin.setVelocityY(speed);
      coin.body.setCircle(20, 2, 2);
    }
  }

  // Screen se bahar gaye items hata do (phone ki memory bachti hai)
  removeOffscreen(group) {
    const limit = GAME.HEIGHT + 60;
    group
      .getChildren()
      .slice()
      .forEach((item) => {
        if (item.y > limit) item.destroy();
      });
  }

  // ---------------- Collisions ----------------
  collectCoin(player, coin) {
    if (this.isOver) return;

    const { x, y } = coin;
    coin.destroy();

    this.score += GAME.COIN_POINTS;
    this.scoreText.setText(`Score: ${this.score}`);
    sfx.coin();
    this.burst(x, y, COLORS.gold, 7);
    this.popText(x, y - 20, `+${GAME.COIN_POINTS}`, '#fde047');
    this.tweens.add({ targets: this.scoreText, scale: 1.15, duration: 80, yoyo: true });

    const newIndex = this.levelIndexFor(this.score);
    if (newIndex > this.levelIndex) {
      this.levelIndex = newIndex;
      this.onLevelUp();
    }
  }

  hitBomb(player, bomb) {
    if (this.isOver) return;

    const { x, y } = bomb;
    bomb.destroy();

    // Hit ke baad thodi der safe (blink karta hai)
    if (this.time.now < this.invincibleUntil) return;

    this.lives -= 1;
    if (this.hearts[this.lives]) this.hearts[this.lives].setAlpha(0.25);

    sfx.hit();
    this.burst(x, y, COLORS.red, 10);
    this.cameras.main.shake(200, 0.012);
    this.cameras.main.flash(150, 255, 80, 80);
    if (navigator.vibrate) navigator.vibrate(120);

    if (this.lives <= 0) {
      this.gameOver();
      return;
    }

    this.invincibleUntil = this.time.now + 1200;
    this.tweens.add({
      targets: this.player,
      alpha: 0.3,
      duration: 100,
      yoyo: true,
      repeat: 5,
      onComplete: () => this.player.setAlpha(1),
    });
  }

  // ---------------- Level up / Game over ----------------
  onLevelUp() {
    const lvl = this.currentLevel();
    this.levelText.setText(`Level ${lvl.level}`);
    sfx.levelUp();
    this.restartSpawner(); // naye level ki speed/delay lagao

    const banner = this.add
      .text(GAME.WIDTH / 2, 400, `LEVEL ${lvl.level}`, {
        fontFamily: FONT,
        fontSize: '80px',
        fontStyle: 'bold',
        color: '#fbbf24',
        stroke: '#0f172a',
        strokeThickness: 10,
      })
      .setOrigin(0.5)
      .setDepth(20)
      .setScale(0.6);

    this.tweens.add({
      targets: banner,
      scale: 1.2,
      alpha: 0,
      duration: 1100,
      ease: 'Sine.easeOut',
      onComplete: () => banner.destroy(),
    });
  }

  gameOver() {
    this.isOver = true;
    if (this.spawner) this.spawner.remove(false);
    this.physics.pause();
    this.player.setTint(0xff6b6b);
    sfx.gameOver();

    // High score save
    const previousBest = storage.getBest();
    const isNew = this.score > previousBest;
    if (isNew) storage.setBest(this.score);

    this.time.delayedCall(800, () => {
      this.scene.start('GameOver', {
        score: this.score,
        best: Math.max(previousBest, this.score),
        isNew,
        level: this.currentLevel().level,
      });
    });
  }

  // ---------------- Effects ----------------
  // Chhote chhote sparks bikhar jate hain
  burst(x, y, color, count = 8) {
    for (let i = 0; i < count; i++) {
      const angle = (Math.PI * 2 * i) / count + Math.random() * 0.5;
      const distance = Phaser.Math.Between(40, 90);
      const spark = this.add.image(x, y, 'spark').setTint(color).setDepth(5);
      this.tweens.add({
        targets: spark,
        x: x + Math.cos(angle) * distance,
        y: y + Math.sin(angle) * distance,
        alpha: 0,
        scale: 0.2,
        duration: 380,
        ease: 'Cubic.easeOut',
        onComplete: () => spark.destroy(),
      });
    }
  }

  // "+10" upar uthkar gayab
  popText(x, y, message, color) {
    const text = this.add
      .text(x, y, message, {
        fontFamily: FONT,
        fontSize: '36px',
        fontStyle: 'bold',
        color,
        stroke: '#000000',
        strokeThickness: 5,
      })
      .setOrigin(0.5)
      .setDepth(6);

    this.tweens.add({
      targets: text,
      y: y - 70,
      alpha: 0,
      duration: 600,
      onComplete: () => text.destroy(),
    });
  }
}

// ==================== GameOverScene ====================
// GameOverScene.js — Game khatam hone ke baad: score, best score, Play Again / Menu.


class GameOverScene extends Phaser.Scene {
  constructor() {
    super('GameOver');
  }

  // GameScene se aaya hua data yahan milta hai
  init(data) {
    this.result = {
      score: data.score ?? 0,
      best: data.best ?? 0,
      isNew: Boolean(data.isNew),
      level: data.level ?? 1,
    };
  }

  create() {
    const { WIDTH: W, HEIGHT: H } = GAME;
    const { score, best, isNew, level } = this.result;

    this.add.image(W / 2, H / 2, 'bg');

    this.add
      .text(W / 2, 190, 'GAME OVER', {
        fontFamily: FONT,
        fontSize: '84px',
        fontStyle: 'bold',
        color: '#f87171',
        stroke: '#450a0a',
        strokeThickness: 12,
      })
      .setOrigin(0.5);

    this.add
      .text(W / 2, 320, 'Your score', {
        fontFamily: FONT,
        fontSize: '34px',
        color: '#cbd5e1',
      })
      .setOrigin(0.5);

    // Score 0 se upar tak ginti ki tarah badhta hai
    const scoreText = this.add
      .text(W / 2, 410, '0', {
        fontFamily: FONT,
        fontSize: '130px',
        fontStyle: 'bold',
        color: '#fbbf24',
        stroke: '#92400e',
        strokeThickness: 12,
      })
      .setOrigin(0.5);

    this.tweens.addCounter({
      from: 0,
      to: score,
      duration: 700,
      onUpdate: (tween) => scoreText.setText(String(Math.floor(tween.getValue()))),
      onComplete: () => scoreText.setText(String(score)),
    });

    if (isNew) {
      const badge = this.add
        .text(W / 2, 520, 'NEW BEST!', {
          fontFamily: FONT,
          fontSize: '46px',
          fontStyle: 'bold',
          color: '#86efac',
          stroke: '#14532d',
          strokeThickness: 8,
        })
        .setOrigin(0.5);
      this.tweens.add({
        targets: badge,
        scale: 1.12,
        duration: 450,
        yoyo: true,
        repeat: -1,
        ease: 'Sine.easeInOut',
      });
    } else {
      this.add
        .text(W / 2, 520, `Best: ${best}`, {
          fontFamily: FONT,
          fontSize: '40px',
          fontStyle: 'bold',
          color: '#fde68a',
          stroke: '#0f172a',
          strokeThickness: 6,
        })
        .setOrigin(0.5);
    }

    this.add
      .text(W / 2, 580, `Level reached: ${level}`, {
        fontFamily: FONT,
        fontSize: '30px',
        color: '#cbd5e1',
      })
      .setOrigin(0.5);

    // Buttons thodi der baad dikhte hain, taki ungli se galti se tap na ho jaye
    this.time.delayedCall(500, () => {
      createButton(this, W / 2, 710, 360, 96, 'PLAY AGAIN', () => this.scene.start('Game'), {
        fontSize: 38,
      });
      createButton(this, W / 2, 830, 360, 78, 'MENU', () => this.scene.start('Menu'), {
        color: COLORS.slate,
        fontSize: 30,
      });

      this.input.keyboard.once('keydown-SPACE', () => this.scene.start('Game'));
      this.input.keyboard.once('keydown-ENTER', () => this.scene.start('Game'));
    });
  }
}

// ==================== game ====================
// game.js — Phaser game ki main configuration aur scenes ki list.


function createGame(parentId) {
  return new Phaser.Game({
    type: Phaser.AUTO,            // WebGL, na chale to Canvas
    parent: parentId,
    width: GAME.WIDTH,
    height: GAME.HEIGHT,
    backgroundColor: '#0f172a',
    disableContextMenu: true,
    scale: {
      mode: Phaser.Scale.FIT,                // har screen size me fit
      autoCenter: Phaser.Scale.CENTER_BOTH,  // beech me
    },
    physics: {
      default: 'arcade',
      arcade: { gravity: { y: 0 }, debug: false },
    },
    input: { activePointers: 2 },
    // Scenes ka order: Boot -> Menu -> Game -> GameOver
    scene: [BootScene, MenuScene, GameScene, GameOverScene],
  });
}

  createGame('game');
})();
    </script>
  </body>
</html>
