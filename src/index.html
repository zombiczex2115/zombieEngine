html_content = """<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZombieEngine v00.3 — 2D Game Engine & C99 Compiler</title>
<style>
  :root {
    --bg-dark: #0f1117;
    --bg-panel: #161922;
    --bg-panel-2: #1e2230;
    --bg-input: #11131a;
    --border: #2a3042;
    --accent: #38bdf8;
    --accent-green: #22c55e;
    --accent-red: #ef4444;
    --accent-amber: #f59e0b;
    --accent-purple: #a855f7;
    --text-main: #e2e8f0;
    --text-muted: #94a3b8;
    --font-ui: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  body {
    background: var(--bg-dark);
    color: var(--text-main);
    font-family: var(--font-ui);
    height: 100vh;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    user-select: none;
  }

  /* TOP BAR */
  #topbar {
    height: 46px;
    background: var(--bg-panel);
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 12px;
    gap: 8px;
    flex-shrink: 0;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 8px;
    font-weight: 800;
    font-size: 14px;
    letter-spacing: 0.4px;
    color: #fff;
    white-space: nowrap;
  }

  .brand-badge {
    background: linear-gradient(135deg, #22c55e, #16a34a);
    color: #052e16;
    font-size: 10px;
    font-weight: 800;
    padding: 2px 6px;
    border-radius: 999px;
  }

  .toolbar-group {
    display: flex;
    align-items: center;
    gap: 6px;
    flex-wrap: nowrap;
  }

  .level-bar {
    display: flex;
    align-items: center;
    gap: 4px;
    background: var(--bg-input);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 2px 6px;
  }

  .level-bar label {
    font-size: 11px;
    color: var(--text-muted);
    font-weight: 600;
  }

  select, input[type="text"], input[type="number"], input[type="color"] {
    background: var(--bg-input);
    color: var(--text-main);
    border: 1px solid var(--border);
    border-radius: 5px;
    font-size: 12px;
    padding: 4px 7px;
    outline: none;
  }

  select:focus, input:focus, textarea:focus {
    border-color: var(--accent);
  }

  input[type="color"] {
    padding: 1px 2px;
    height: 26px;
    width: 38px;
    cursor: pointer;
  }

  button {
    background: var(--bg-panel-2);
    color: var(--text-main);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 5px 10px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 5px;
    transition: background 0.14s, border-color 0.14s, transform 0.08s;
    white-space: nowrap;
  }

  button:hover:not(:disabled) {
    background: #272d40;
    border-color: #3d4663;
  }

  button:active:not(:disabled) {
    transform: translateY(1px);
  }

  button:disabled {
    opacity: 0.4;
    cursor: not-allowed;
  }

  button.btn-play {
    background: #15803d;
    border-color: #22c55e;
    color: #fff;
  }

  button.btn-play:hover:not(:disabled) {
    background: #16a34a;
  }

  button.btn-play.playing {
    background: #b91c1c;
    border-color: #ef4444;
  }

  button.btn-accent {
    background: #0369a1;
    border-color: #38bdf8;
    color: #fff;
  }

  button.btn-accent:hover:not(:disabled) {
    background: #0284c7;
  }

  button.btn-danger {
    background: rgba(239, 68, 68, 0.14);
    border-color: rgba(239, 68, 68, 0.4);
    color: #fca5a5;
  }

  button.btn-danger:hover:not(:disabled) {
    background: rgba(239, 68, 68, 0.25);
  }

  /* MAIN WORKSPACE */
  #workspace {
    flex: 1;
    display: flex;
    min-height: 0;
  }

  /* LEFT SIDEBAR: HIERARCHY */
  #left-panel {
    width: 235px;
    background: var(--bg-panel);
    border-right: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    flex-shrink: 0;
  }

  .panel-header {
    padding: 8px 10px;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.6px;
    color: var(--text-muted);
    background: var(--bg-panel-2);
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .add-buttons {
    padding: 8px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5px;
    border-bottom: 1px solid var(--border);
  }

  .add-buttons button {
    justify-content: center;
    font-size: 11px;
    padding: 5px 6px;
  }

  #object-list {
    flex: 1;
    overflow-y: auto;
    padding: 6px;
    display: flex;
    flex-direction: column;
    gap: 3px;
  }

  .obj-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 6px 8px;
    border-radius: 6px;
    cursor: pointer;
    font-size: 12px;
    border: 1px solid transparent;
  }

  .obj-item:hover {
    background: var(--bg-panel-2);
  }

  .obj-item.selected {
    background: rgba(56, 189, 248, 0.14);
    border-color: rgba(56, 189, 248, 0.45);
    color: #fff;
  }

  .obj-item-left {
    display: flex;
    align-items: center;
    gap: 7px;
    overflow: hidden;
  }

  .color-dot {
    width: 10px;
    height: 10px;
    border-radius: 3px;
    flex-shrink: 0;
    border: 1px solid rgba(255,255,255,0.25);
  }

  .obj-tag-pill {
    font-size: 10px;
    padding: 1px 5px;
    border-radius: 4px;
    background: var(--bg-input);
    color: var(--text-muted);
    border: 1px solid var(--border);
  }

  /* CENTER AREA: VIEWPORT + CONSOLE */
  #center-column {
    flex: 1;
    display: flex;
    flex-direction: column;
    min-width: 0;
    background: #0b0d12;
  }

  #viewport-wrap {
    flex: 1;
    position: relative;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  canvas#gameCanvas {
    background: #121726;
    box-shadow: 0 0 0 1px var(--border), 0 12px 40px rgba(0, 0, 0, 0.65);
    max-width: 100%;
    max-height: 100%;
  }

  .hud-overlay {
    position: absolute;
    top: 10px;
    left: 12px;
    right: 12px;
    pointer-events: none;
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 10px;
  }

  .hud-pill {
    background: rgba(15, 17, 23, 0.82);
    backdrop-filter: blur(6px);
    border: 1px solid var(--border);
    padding: 5px 10px;
    border-radius: 7px;
    font-size: 12px;
    color: var(--text-main);
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .hud-pill strong {
    color: var(--accent);
  }

  .viewport-hint {
    position: absolute;
    bottom: 8px;
    left: 50%;
    transform: translateX(-50%);
    background: rgba(15, 17, 23, 0.8);
    border: 1px solid var(--border);
    color: var(--text-muted);
    font-size: 11px;
    padding: 3px 10px;
    border-radius: 999px;
    pointer-events: none;
    white-space: nowrap;
  }

  /* CONSOLE */
  #console-panel {
    height: 148px;
    background: var(--bg-panel);
    border-top: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    flex-shrink: 0;
  }

  #console-logs {
    flex: 1;
    overflow-y: auto;
    padding: 6px 10px;
    font-family: var(--font-mono);
    font-size: 11.5px;
    line-height: 1.45;
    user-select: text;
  }

  .log-line {
    padding: 1px 0;
    border-bottom: 1px solid rgba(255,255,255,0.03);
  }

  .log-info { color: #cbd5e1; }
  .log-c { color: #7dd3fc; }
  .log-warn { color: #fcd34d; }
  .log-err { color: #fca5a5; font-weight: 600; }
  .log-ok { color: #86efac; }

  /* RIGHT SIDEBAR: INSPECTOR */
  #right-panel {
    width: 350px;
    background: var(--bg-panel);
    border-left: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    flex-shrink: 0;
  }

  .tabs {
    display: flex;
    background: var(--bg-panel-2);
    border-bottom: 1px solid var(--border);
  }

  .tab-btn {
    flex: 1;
    border: none;
    border-radius: 0;
    border-bottom: 2px solid transparent;
    background: transparent;
    padding: 8px 6px;
    font-size: 11.5px;
    justify-content: center;
  }

  .tab-btn.active {
    color: var(--accent);
    border-bottom-color: var(--accent);
    background: rgba(56, 189, 248, 0.08);
  }

  #inspector-content {
    flex: 1;
    overflow-y: auto;
    padding: 10px;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .section-box {
    background: var(--bg-panel-2);
    border: 1px solid var(--border);
    border-radius: 7px;
    padding: 9px;
    display: flex;
    flex-direction: column;
    gap: 7px;
  }

  .section-title {
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    color: var(--text-muted);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 7px;
  }

  .field {
    display: flex;
    flex-direction: column;
    gap: 3px;
  }

  .field label {
    font-size: 11px;
    color: var(--text-muted);
  }

  .checkbox-row {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 12px;
    cursor: pointer;
  }

  /* SPRITE EDITOR */
  .sprite-workspace {
    display: flex;
    gap: 10px;
    align-items: flex-start;
  }

  canvas#spriteGridCanvas {
    border: 1px solid var(--border);
    border-radius: 6px;
    background: repeating-conic-gradient(#1f2433 0% 25%, #161a26 0% 50%) 50% / 16px 16px;
    cursor: crosshair;
    flex-shrink: 0;
  }

  .sprite-controls {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .palette-grid {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 4px;
  }

  .swatch {
    height: 20px;
    border-radius: 4px;
    border: 1px solid rgba(255,255,255,0.2);
    cursor: pointer;
  }

  .swatch.active {
    outline: 2px solid #fff;
    outline-offset: 1px;
  }

  /* EVENTS & C CODE */
  .event-card {
    background: var(--bg-input);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 7px;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .event-row {
    display: flex;
    align-items: center;
    gap: 5px;
    flex-wrap: wrap;
  }

  .event-row span {
    font-size: 11px;
    color: var(--text-muted);
  }

  textarea.code-editor {
    width: 100%;
    min-height: 250px;
    background: #0b0e14;
    color: #e2e8f0;
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 8px;
    font-family: var(--font-mono);
    font-size: 12px;
    line-height: 1.45;
    resize: vertical;
    tab-size: 2;
    user-select: text;
  }

  .c-api-help {
    font-size: 11px;
    color: var(--text-muted);
    background: var(--bg-input);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 7px;
    line-height: 1.45;
    font-family: var(--font-mono);
    user-select: text;
  }

  /* MODAL */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.72);
    display: none;
    align-items: center;
    justify-content: center;
    z-index: 100;
    padding: 16px;
  }

  .modal-backdrop.open {
    display: flex;
  }

  .modal-card {
    width: 100%;
    max-width: 540px;
    background: var(--bg-panel);
    border: 1px solid var(--border);
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 20px 60px rgba(0,0,0,0.7);
  }

  .modal-body {
    padding: 14px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    font-size: 12.5px;
    line-height: 1.5;
  }

  .shortcut-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 12px;
  }

  .shortcut-table td {
    padding: 6px 8px;
    border-bottom: 1px solid var(--border);
  }

  .kbd {
    font-family: var(--font-mono);
    background: var(--bg-input);
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 1px 6px;
    font-size: 11px;
    color: var(--accent);
  }
</style>
</head>
<body>

  <!-- TOP TOOLBAR -->
  <div id="topbar">
    <div class="brand">
      <span>🧟 ZombieEngine</span>
      <span class="brand-badge">v00.3</span>
    </div>

    <div class="level-bar">
      <label>Poziom:</label>
      <select id="levelSelect" title="Wybierz poziom"></select>
      <button id="btnAddLevel" title="Nowy poziom">+ Poziom</button>
      <button id="btnRenameLevel" title="Zmień nazwę poziomu">✎</button>
    </div>

    <div class="toolbar-group">
      <button id="btnPlay" class="btn-play" title="Uruchom lub zatrzymaj grę">▶ GRAJ</button>
      <button id="btnUndo" title="Cofnij (Ctrl+Z)">↶</button>
      <button id="btnRedo" title="Ponów (Ctrl+Y)">↷</button>
      <button id="btnAudio" title="Włącz / wycisz dźwięki Web Audio">🔊 SFX</button>
    </div>

    <div class="toolbar-group">
      <button id="btnSaveJson" title="Zapisz projekt do pliku JSON">💾 JSON</button>
      <button id="btnLoadJson" title="Wczytaj projekt z pliku JSON">📂 Wczytaj</button>
      <input type="file" id="jsonFileInput" accept=".json,application/json" style="display:none">
      <button id="btnExportHtml" class="btn-accent" title="Eksportuj grę wielopoziomową do pliku HTML">⬇ Eksport HTML</button>
      <button id="btnShortcuts" title="Skróty klawiszowe">?</button>
    </div>
  </div>

  <!-- MAIN WORKSPACE -->
  <div id="workspace">
    <!-- LEFT HIERARCHY -->
    <div id="left-panel">
      <div class="panel-header">
        <span>Obiekty na scenie</span>
        <span id="objCountBadge">0</span>
      </div>
      <div class="add-buttons">
        <button id="addPlayer">+ Gracz</button>
        <button id="addZombie">+ Zombie</button>
        <button id="addWall">+ Platforma</button>
        <button id="addCoin">+ Moneta</button>
        <button id="addSpike">+ Kolce</button>
        <button id="addPortal">+ Portal</button>
      </div>
      <div id="object-list"></div>
    </div>

    <!-- CENTER VIEWPORT + CONSOLE -->
    <div id="center-column">
      <div id="viewport-wrap">
        <canvas id="gameCanvas" width="840" height="480"></canvas>
        <div class="hud-overlay">
          <div class="hud-pill">
            <span>Punkty: <strong id="hudScore">0</strong></span>
            <span>Poziom: <strong id="hudLevel">1</strong></span>
            <span>Tryb: <strong id="hudMode">EDYTOR</strong></span>
          </div>
          <div class="hud-pill" id="hudAudioStatus">🔊 SFX: ON</div>
        </div>
        <div class="viewport-hint" id="viewportHint">
          Przeciągnij obiekt myszką • Shift = przyciąganie do siatki • Del = usuń • Ctrl+D = duplikuj • WASD/Strzałki + Spacja + F (strzał)
        </div>
      </div>

      <div id="console-panel">
        <div class="panel-header">
          <span>Konsola ZombieC &amp; Silnika</span>
          <button id="btnClearConsole" style="padding:2px 7px;font-size:10px;">Wyczyść</button>
        </div>
        <div id="console-logs"></div>
      </div>
    </div>

    <!-- RIGHT INSPECTOR -->
    <div id="right-panel">
      <div class="tabs">
        <button class="tab-btn active" data-tab="props">Właściwości</button>
        <button class="tab-btn" data-tab="sprite">Sprite 8×8</button>
        <button class="tab-btn" data-tab="events">Zdarzenia</button>
        <button class="tab-btn" data-tab="code">Kod C99</button>
      </div>
      <div id="inspector-content"></div>
    </div>
  </div>

  <!-- SHORTCUTS MODAL -->
  <div class="modal-backdrop" id="shortcutsModal">
    <div class="modal-card">
      <div class="panel-header">
        <span>Skróty klawiszowe &amp; API ZombieEngine v00.3</span>
        <button id="btnCloseModal">✕</button>
      </div>
      <div class="modal-body">
        <table class="shortcut-table">
          <tr><td><span class="kbd">Ctrl + Z</span> / <span class="kbd">Ctrl + Y</span></td><td>Cofnij / Ponów zmianę na scenie</td></tr>
          <tr><td><span class="kbd">Ctrl + D</span></td><td>Duplikuj zaznaczony obiekt</td></tr>
          <tr><td><span class="kbd">Delete</span> / <span class="kbd">Backspace</span></td><td>Usuń zaznaczony obiekt (poza trybem gry)</td></tr>
          <tr><td><span class="kbd">Shift + Przeciągnij</span></td><td>Przyciąganie obiektu do siatki 20px</td></tr>
          <tr><td><span class="kbd">A / D</span> lub <span class="kbd">← / →</span></td><td>Ruch gracza w lewo / prawo</td></tr>
          <tr><td><span class="kbd">W</span> / <span class="kbd">↑</span> / <span class="kbd">Spacja</span></td><td>Skok gracza</td></tr>
          <tr><td><span class="kbd">F</span></td><td>Strzał pociskiem (zgodnie ze skryptem C Gracza)</td></tr>
        </table>
      </div>
    </div>
  </div>

<script>
(() => {
  // =========================================================================
  // 1. WEB AUDIO API SFX SYNTHESIZER
  // =========================================================================
  const AudioEngine = {
    enabled: true,
    ctx: null,
    ensureCtx() {
      if (!this.ctx) {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (AudioCtx) this.ctx = new AudioCtx();
      }
      if (this.ctx && this.ctx.state === "suspended") {
        this.ctx.resume().catch(() => {});
      }
    },
    play(type = "jump") {
      if (!this.enabled) return;
      this.ensureCtx();
      if (!this.ctx) return;
      const now = this.ctx.currentTime;
      const osc = this.ctx.createOscillator();
      const gain = this.ctx.createGain();
      osc.connect(gain);
      gain.connect(this.ctx.destination);

      if (type === "jump") {
        osc.type = "square";
        osc.frequency.setValueAtTime(190, now);
        osc.frequency.exponentialRampToValueAtTime(520, now + 0.13);
        gain.gain.setValueAtTime(0.08, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.14);
        osc.start(now);
        osc.stop(now + 0.14);
      } else if (type === "shoot") {
        osc.type = "sawtooth";
        osc.frequency.setValueAtTime(680, now);
        osc.frequency.exponentialRampToValueAtTime(140, now + 0.11);
        gain.gain.setValueAtTime(0.08, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
        osc.start(now);
        osc.stop(now + 0.12);
      } else if (type === "coin") {
        osc.type = "triangle";
        osc.frequency.setValueAtTime(740, now);
        osc.frequency.setValueAtTime(1110, now + 0.06);
        gain.gain.setValueAtTime(0.11, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.16);
        osc.start(now);
        osc.stop(now + 0.16);
      } else if (type === "hit") {
        osc.type = "sawtooth";
        osc.frequency.setValueAtTime(170, now);
        osc.frequency.linearRampToValueAtTime(65, now + 0.18);
        gain.gain.setValueAtTime(0.12, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.19);
        osc.start(now);
        osc.stop(now + 0.19);
      } else if (type === "portal") {
        osc.type = "sine";
        osc.frequency.setValueAtTime(320, now);
        osc.frequency.exponentialRampToValueAtTime(880, now + 0.28);
        gain.gain.setValueAtTime(0.12, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
        osc.start(now);
        osc.stop(now + 0.3);
      }
    }
  };

  // =========================================================================
  // 2. SPRITE PRESETS (8x8 PIXEL ART)
  // =========================================================================
  const SPRITE_PRESETS = {
    empty: Array.from({ length: 8 }, () => Array(8).fill("")),
    hero: [
      "........",
      "..####..",
      ".######.",
      ".##..##.",
      "..####..",
      ".######.",
      "..#..#..",
      ".##..##."
    ],
    zombie: [
      "........",
      "..####..",
      ".######.",
      ".#.##.#.",
      "..####..",
      ".######.",
      "..#..#..",
      ".#....#."
    ],
    coin: [
      "........",
      "..####..",
      ".##..##.",
      ".##.##..",
      ".##.##..",
      ".##..##.",
      "..####..",
      "........"
    ],
    portal: [
      "..####..",
      ".######.",
      "###..###",
      "##....##",
      "##....##",
      "###..###",
      ".######.",
      "..####.."
    ]
  };

  function presetToMatrix(presetName, color = "#38bdf8") {
    const tpl = SPRITE_PRESETS[presetName] || SPRITE_PRESETS.empty;
    return tpl.map(row => row.split("").map(ch => (ch === "#" ? color : "")));
  }

  function cloneSprite(sprite) {
    if (!Array.isArray(sprite) || sprite.length !== 8) {
      return presetToMatrix("empty");
    }
    return sprite.map(row => (Array.isArray(row) ? [...row] : Array(8).fill("")));
  }

  // =========================================================================
  // 3. DEFAULT C99 SCRIPTS PER TAG
  // =========================================================================
  const DEFAULT_C_SCRIPTS = {
    player: `// Kod C99 dla Gracza w ZombieEngine v00.3
float speed = 230.0;
float jump_force = 470.0;
float fire_cd = 0.0;

void update(float dt) {
  if (fire_cd > 0.0) {
    fire_cd = fire_cd - dt;
  }

  float vx = 0.0;
  if (key_down("KeyA") || key_down("ArrowLeft")) {
    vx = -speed;
  }
  if (key_down("KeyD") || key_down("ArrowRight")) {
    vx = speed;
  }
  set_vel_x(vx);

  if (key_pressed("Space") || key_pressed("KeyW") || key_pressed("ArrowUp")) {
    jump(jump_force);
    play_sfx("jump");
  }

  if (key_pressed("KeyF") && fire_cd <= 0.0) {
    float dir = (vx < 0.0) ? -1.0 : 1.0;
    spawn_bullet(dir * 520.0, -30.0);
    play_sfx("shoot");
    fire_cd = 0.25;
    print("Wystrzelono pocisk!");
  }
}

void on_collision(char* other_tag) {
  if (other_tag == "coin") {
    add_score(10);
    play_sfx("coin");
    print("+10 pkt za monete!");
  }
  if (other_tag == "spike" || other_tag == "zombie") {
    play_sfx("hit");
    respawn();
    print("Kontakt z zagrozeniem - respawn!");
  }
  if (other_tag == "portal") {
    play_sfx("portal");
    next_level();
  }
}`,
    zombie: `// Kod C99 dla Zombie
float patrol_speed = 85.0;
float dir = 1.0;
float timer = 0.0;

void update(float dt) {
  timer = timer + dt;
  if (timer > 2.2) {
    dir = -dir;
    timer = 0.0;
  }
  set_vel_x(dir * patrol_speed);
}

void on_collision(char* other_tag) {
  if (other_tag == "bullet") {
    add_score(25);
    play_sfx("hit");
    print("Zombie pokonany! +25 pkt");
    destroy_self();
  }
}`,
    coin: `// Kod C99 dla Monety
void on_collision(char* other_tag) {
  if (other_tag == "player") {
    destroy_self();
  }
}`,
    spike: `// Kolce - obslugiwane przez gracza lub zdarzenia`,
    portal: `// Portal - przenosi do kolejnego poziomu`,
    wall: `// Platforma / sciana`,
    custom: `// Wlasny skrypt C99
void update(float dt) {
  // Napisz logike obiektu
}

void on_collision(char* other_tag) {
  // Reakcja na kolizje
}`
  };

  // =========================================================================
  // 4. INITIAL MULTI-LEVEL PROJECT DATA
  // =========================================================================
  let nextIdCounter = 100;
  function genId(prefix = "obj") {
    nextIdCounter += 1;
    return `${prefix}_${nextIdCounter}`;
  }

  function makeObj(partial) {
    const tag = partial.tag || "wall";
    return {
      id: partial.id || genId(tag),
      name: partial.name || "Obiekt",
      tag,
      x: partial.x ?? 100,
      y: partial.y ?? 200,
      w: partial.w ?? 40,
      h: partial.h ?? 40,
      color: partial.color || "#38bdf8",
      gravity: partial.gravity ?? false,
      solid: partial.solid ?? true,
      useSprite: partial.useSprite ?? false,
      sprite: cloneSprite(partial.sprite || presetToMatrix("empty")),
      events: Array.isArray(partial.events) ? partial.events : [],
      cCode: partial.cCode !== undefined ? partial.cCode : (DEFAULT_C_SCRIPTS[tag] || DEFAULT_C_SCRIPTS.custom)
    };
  }

  function createDefaultProject() {
    return {
      version: "00.3",
      activeLevelIndex: 0,
      levels: [
        {
          name: "Poziom 1 - Ruiny",
          gravity: 980,
          cameraFollow: true,
          objects: [
            makeObj({
              id: "p1_floor1", name: "Ziemia Start", tag: "wall",
              x: 40, y: 400, w: 560, h: 48, color: "#334155", solid: true
            }),
            makeObj({
              id: "p1_floor2", name: "Most", tag: "wall",
              x: 680, y: 360, w: 360, h: 48, color: "#334155", solid: true
            }),
            makeObj({
              id: "p1_step1", name: "Stopień 1", tag: "wall",
              x: 260, y: 330, w: 110, h: 24, color: "#475569", solid: true
            }),
            makeObj({
              id: "p1_step2", name: "Półka Górna", tag: "wall",
              x: 430, y: 260, w: 140, h: 24, color: "#475569", solid: true
            }),
            makeObj({
              id: "p1_hero", name: "Gracz", tag: "player",
              x: 90, y: 330, w: 34, h: 42, color: "#38bdf8",
              gravity: true, solid: true,
              useSprite: true, sprite: presetToMatrix("hero", "#38bdf8")
            }),
            makeObj({
              id: "p1_zombie1", name: "Zombie Zwiadowca", tag: "zombie",
              x: 450, y: 205, w: 34, h: 42, color: "#22c55e",
              gravity: true, solid: true,
              useSprite: true, sprite: presetToMatrix("zombie", "#22c55e")
            }),
            makeObj({
              id: "p1_coin1", name: "Moneta 1", tag: "coin",
              x: 300, y: 285, w: 22, h: 22, color: "#facc15",
              gravity: false, solid: false,
              useSprite: true, sprite: presetToMatrix("coin", "#facc15")
            }),
            makeObj({
              id: "p1_coin2", name: "Moneta 2", tag: "coin",
              x: 760, y: 310, w: 22, h: 22, color: "#facc15",
              gravity: false, solid: false,
              useSprite: true, sprite: presetToMatrix("coin", "#facc15")
            }),
            makeObj({
              id: "p1_spike1", name: "Kolce", tag: "spike",
              x: 610, y: 428, w: 60, h: 20, color: "#ef4444",
              gravity: false, solid: false
            }),
            makeObj({
              id: "p1_portal", name: "Portal Poziom 2", tag: "portal",
              x: 970, y: 292, w: 42, h: 64, color: "#a855f7",
              gravity: false, solid: false,
              useSprite: true, sprite: presetToMatrix("portal", "#c084fc")
            })
          ]
        },
        {
          name: "Poziom 2 - Bastion",
          gravity: 980,
          cameraFollow: true,
          objects: [
            makeObj({
              id: "p2_f1", name: "Platforma A", tag: "wall",
              x: 40, y: 410, w: 320, h: 44, color: "#334155", solid: true
            }),
            makeObj({
              id: "p2_f2", name: "Platforma B", tag: "wall",
              x: 420, y: 340, w: 280, h: 36, color: "#475569", solid: true
            }),
            makeObj({
              id: "p2_f3", name: "Platforma C", tag: "wall",
              x: 760, y: 280, w: 260, h: 36, color: "#334155", solid: true
            }),
            makeObj({
              id: "p2_hero", name: "Gracz", tag: "player",
              x: 80, y: 340, w: 34, h: 42, color: "#38bdf8",
              gravity: true, solid: true,
              useSprite: true, sprite: presetToMatrix("hero", "#38bdf8")
            }),
            makeObj({
              id: "p2_z1", name: "Zombie Strażnik", tag: "zombie",
              x: 500, y: 280, w: 34, h: 42, color: "#22c55e",
              gravity: true, solid: true,
              useSprite: true, sprite: presetToMatrix("zombie", "#22c55e")
            }),
            makeObj({
              id: "p2_coin", name: "Złota Moneta", tag: "coin",
              x: 550, y: 230, w: 22, h: 22, color: "#facc15",
              gravity: false, solid: false,
              useSprite: true, sprite: presetToMatrix("coin", "#facc15")
            }),
            makeObj({
              id: "p2_portal", name: "Portal Finał", tag: "portal",
              x: 940, y: 212, w: 42, h: 64, color: "#a855f7",
              gravity: false, solid: false,
              useSprite: true, sprite: presetToMatrix("portal", "#c084fc")
            })
          ]
        }
      ]
    };
  }

  // =========================================================================
  // 5. STATE, UNDO/REDO & CONSOLE
  // =========================================================================
  let project = createDefaultProject();
  let selectedId = project.levels[0].objects[4].id;
  let activeTab = "props";
  let isPlaying = false;
  let score = 0;

  // Sprite editor state
  let spriteBrushColor = "#38bdf8";
  let spriteEraser = false;
  let spritePainting = false;

  // Undo / Redo history
  const undoStack = [];
  const redoStack = [];

  function snapshotProject() {
    return JSON.stringify(project);
  }

  function pushUndo() {
    if (isPlaying) return;
    undoStack.push(snapshotProject());
    if (undoStack.length > 40) undoStack.shift();
    redoStack.length = 0;
    updateUndoRedoButtons();
  }

  function undo() {
    if (isPlaying || undoStack.length === 0) return;
    redoStack.push(snapshotProject());
    project = JSON.parse(undoStack.pop());
    ensureSelectionValid();
    refreshAllUI();
    logMsg("Cofnięto zmianę (Undo).", "log-info");
  }

  function redo() {
    if (isPlaying || redoStack.length === 0) return;
    undoStack.push(snapshotProject());
    project = JSON.parse(redoStack.pop());
    ensureSelectionValid();
    refreshAllUI();
    logMsg("Ponowiono zmianę (Redo).", "log-info");
  }

  function updateUndoRedoButtons() {
    document.getElementById("btnUndo").disabled = isPlaying || undoStack.length === 0;
    document.getElementById("btnRedo").disabled = isPlaying || redoStack.length === 0;
  }

  function currentLevel() {
    return project.levels[project.activeLevelIndex] || project.levels[0];
  }

  function getSelectedObject() {
    return currentLevel().objects.find(o => o.id === selectedId) || null;
  }

  function ensureSelectionValid() {
    const objs = currentLevel().objects;
    if (!objs.some(o => o.id === selectedId)) {
      selectedId = objs.length ? objs[0].id : null;
    }
  }

  const consoleLogsEl = document.getElementById("console-logs");
  function logMsg(msg, cls = "log-info") {
    const div = document.createElement("div");
    div.className = `log-line ${cls}`;
    const time = new Date().toLocaleTimeString("pl-PL", { hour12: false });
    div.textContent = `[${time}] ${msg}`;
    consoleLogsEl.appendChild(div);
    consoleLogsEl.scrollTop = consoleLogsEl.scrollHeight;
  }

  document.getElementById("btnClearConsole").addEventListener("click", () => {
    consoleLogsEl.innerHTML = "";
  });

  // =========================================================================
  // 6. ZOMBIEC (C99 SUBSET COMPILER / TRANSPILER)
  // =========================================================================
  function compileZombieC(cSource, objName) {
    const compiled = {
      hasUpdate: false,
      hasCollision: false,
      updateFn: null,
      collisionFn: null,
      error: null
    };

    if (!cSource || !cSource.trim()) return compiled;

    // Basic syntax checks for common C mistakes
    const lines = cSource.split("\n");
    let braceBalance = 0;
    for (let i = 0; i < lines.length; i++) {
      const raw = lines[i];
      const noComment = raw.replace(/\/\/.*$/, "").trim();
      for (const ch of noComment) {
        if (ch === "{") braceBalance++;
        if (ch === "}") braceBalance--;
      }
      if (braceBalance < 0) {
        compiled.error = `${objName} (linia ${i + 1}): Nieoczekiwany nawias '}'`;
        return compiled;
      }
      if (
        noComment &&
        !noComment.endsWith("{") &&
        !noComment.endsWith("}") &&
        !noComment.endsWith(";") &&
        !noComment.startsWith("#") &&
        !/^(if|else|for|while)\b/.test(noComment)
      ) {
        compiled.error = `${objName} (linia ${i + 1}): Brak średnika ';' na końcu instrukcji: "${noComment}"`;
        return compiled;
      }
    }
    if (braceBalance !== 0) {
      compiled.error = `${objName}: Niedomknięty nawias klamrowy '{' (${braceBalance > 0 ? "brakuje '}'" : "za dużo '}'"})`;
      return compiled;
    }

    // Extract update(float dt) and on_collision(char* other_tag)
    const updateMatch = cSource.match(/void\s+update\s*\(\s*float\s+(\w+)\s*\)\s*\{([\s\S]*)\}/);
    const colMatch = cSource.match(/void\s+on_collision\s*\(\s*char\s*\*\s*(\w+)\s*\)\s*\{([\s\S]*)\}/);

    // Top-level variables outside functions
    let topSection = cSource;
    if (updateMatch) topSection = topSection.replace(updateMatch[0], "");
    if (colMatch) topSection = topSection.replace(colMatch[0], "");

    function translateCBlock(block) {
      return block
        .replace(/\/\/.*$/gm, "")
        .replace(/\b(int|float|double|bool|char\s*\*)\s+/g, "let ")
        .replace(/\btrue\b/g, "true")
        .replace(/\bfalse\b/g, "false");
    }

    const topJs = translateCBlock(topSection);

    try {
      if (updateMatch) {
        compiled.hasUpdate = true;
        const dtParam = updateMatch[1];
        const bodyJs = translateCBlock(updateMatch[2]);
        const fnBody = `
          ${topJs}
          return function(${dtParam}, api) {
            const {
              move, set_pos, set_vel, set_vel_x, set_vel_y,
              jump, key_down, key_pressed, spawn_bullet,
              add_score, destroy_self, set_color, print,
              play_sfx, next_level, respawn
            } = api;
            ${bodyJs}
          };
        `;
        const factory = new Function(fnBody);
        compiled.updateFn = factory();
      }

      if (colMatch) {
        compiled.hasCollision = true;
        const tagParam = colMatch[1];
        const colBodyJs = translateCBlock(colMatch[2]);
        const colFactory = new Function(`
          ${topJs}
          return function(${tagParam}, api) {
            const {
              move, set_pos, set_vel, set_vel_x, set_vel_y,
              jump, key_down, key_pressed, spawn_bullet,
              add_score, destroy_self, set_color, print,
              play_sfx, next_level, respawn
            } = api;
            ${colBodyJs}
          };
        `);
        compiled.collisionFn = colFactory();
      }
    } catch (err) {
      compiled.error = `${objName}: Błąd kompilacji C99 -> ${err.message}`;
    }

    return compiled;
  }

  // =========================================================================
  // 7. RUNTIME GAME ENGINE, PARTICLES & CAMERA
  // =========================================================================
  const canvas = document.getElementById("gameCanvas");
  const ctx = canvas.getContext("2d");

  const keysDown = new Set();
  const keysPressed = new Set();

  window.addEventListener("keydown", (e) => {
    if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", "Space"].includes(e.code) && isPlaying) {
      e.preventDefault();
    }
    if (!keysDown.has(e.code)) {
      keysPressed.add(e.code);
    }
    keysDown.add(e.code);

    // Editor shortcuts
    if (!isPlaying && document.activeElement.tagName !== "TEXTAREA" && document.activeElement.tagName !== "INPUT") {
      if ((e.ctrlKey || e.metaKey) && e.code === "KeyZ" && !e.shiftKey) {
        e.preventDefault();
        undo();
      } else if (((e.ctrlKey || e.metaKey) && e.code === "KeyY") || ((e.ctrlKey || e.metaKey) && e.shiftKey && e.code === "KeyZ")) {
        e.preventDefault();
        redo();
      } else if ((e.ctrlKey || e.metaKey) && e.code === "KeyD") {
        e.preventDefault();
        duplicateSelected();
      } else if (e.code === "Delete" || e.code === "Backspace") {
        deleteSelected();
      }
    }
  });

  window.addEventListener("keyup", (e) => {
    keysDown.delete(e.code);
  });

  let runtimeState = null;

  function spawnParticles(x, y, color, count = 10) {
    if (!runtimeState) return;
    for (let i = 0; i < count; i++) {
      const angle = Math.random() * Math.PI * 2;
      const speed = 50 + Math.random() * 180;
      runtimeState.particles.push({
        x,
        y,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed - 40,
        life: 0.25 + Math.random() * 0.35,
        maxLife: 0.6,
        size: 3 + Math.random() * 4,
        color
      });
    }
  }

  function startPlayMode() {
    const lvl = currentLevel();
    const compiledMap = new Map();
    let hasError = false;

    for (const o of lvl.objects) {
      const comp = compileZombieC(o.cCode, o.name);
      if (comp.error) {
        logMsg(comp.error, "log-err");
        hasError = true;
      }
      compiledMap.set(o.id, comp);
    }

    if (hasError) {
      logMsg("Popraw błędy składni C99 przed uruchomieniem gry!", "log-warn");
      return;
    }

    score = 0;
    document.getElementById("hudScore").textContent = "0";
    document.getElementById("hudLevel").textContent = String(project.activeLevelIndex + 1);
    document.getElementById("hudMode").textContent = "GRA";

    const entities = lvl.objects.map(o => ({
      ...JSON.parse(JSON.stringify(o)),
      vx: 0,
      vy: 0,
      onGround: false,
      spawnX: o.x,
      spawnY: o.y,
      destroyed: false,
      compiled: compiledMap.get(o.id)
    }));

    const player = entities.find(e => e.tag === "player") || null;

    runtimeState = {
      entities,
      bullets: [],
      particles: [],
      camX: player ? Math.max(0, player.x - canvas.width * 0.35) : 0,
      camY: 0,
      levelTransitioning: false
    };

    isPlaying = true;
    updatePlayButtons();
    logMsg(`Uruchomiono poziom: "${lvl.name}"`, "log-ok");
  }

  function stopPlayMode() {
    isPlaying = false;
    runtimeState = null;
    document.getElementById("hudMode").textContent = "EDYTOR";
    updatePlayButtons();
    logMsg("Zatrzymano grę — powrót do edytora.", "log-info");
  }

  function updatePlayButtons() {
    const btn = document.getElementById("btnPlay");
    if (isPlaying) {
      btn.textContent = "■ STOP";
      btn.classList.add("playing");
    } else {
      btn.textContent = "▶ GRAJ";
      btn.classList.remove("playing");
    }
    updateUndoRedoButtons();
  }

  function advanceToNextLevel() {
    if (!runtimeState || runtimeState.levelTransitioning) return;
    runtimeState.levelTransitioning = true;
    const nextIdx = project.activeLevelIndex + 1;
    if (nextIdx < project.levels.length) {
      project.activeLevelIndex = nextIdx;
      document.getElementById("levelSelect").value = String(nextIdx);
      logMsg(`Przejście do poziomu ${nextIdx + 1}: ${currentLevel().name}`, "log-ok");
      setTimeout(() => {
        if (isPlaying) startPlayMode();
      }, 60);
    } else {
      logMsg("Gratulacje! Ukończyłeś wszystkie poziomy w tym projekcie!", "log-ok");
      stopPlayMode();
    }
  }

  function buildEntityApi(ent, list) {
    return {
      move: (dx, dy) => { ent.x += Number(dx) || 0; ent.y += Number(dy) || 0; },
      set_pos: (x, y) => { ent.x = Number(x) || 0; ent.y = Number(y) || 0; },
      set_vel: (vx, vy) => { ent.vx = Number(vx) || 0; ent.vy = Number(vy) || 0; },
      set_vel_x: (vx) => { ent.vx = Number(vx) || 0; },
      set_vel_y: (vy) => { ent.vy = Number(vy) || 0; },
      jump: (force = 450) => {
        if (ent.onGround) {
          ent.vy = -(Number(force) || 450);
          ent.onGround = false;
          spawnParticles(ent.x + ent.w / 2, ent.y + ent.h, ent.color, 7);
        }
      },
      key_down: (code) => keysDown.has(code),
      key_pressed: (code) => keysPressed.has(code),
      spawn_bullet: (vx = 500, vy = 0) => {
        if (!runtimeState) return;
        const bx = Number(vx) >= 0 ? ent.x + ent.w + 4 : ent.x - 16;
        const by = ent.y + ent.h * 0.45;
        runtimeState.bullets.push({
          x: bx,
          y: by,
          w: 12,
          h: 6,
          vx: Number(vx) || 500,
          vy: Number(vy) || 0,
          color: "#38bdf8",
          life: 1.8
        });
        spawnParticles(bx, by, "#38bdf8", 5);
      },
      add_score: (pts = 10) => {
        score += Number(pts) || 0;
        document.getElementById("hudScore").textContent = String(score);
      },
      destroy_self: () => {
        ent.destroyed = true;
        spawnParticles(ent.x + ent.w / 2, ent.y + ent.h / 2, ent.color, 14);
      },
      set_color: (hex) => {
        if (typeof hex === "string") ent.color = hex;
      },
      print: (msg) => {
        logMsg(`[C:${ent.name}] ${String(msg)}`, "log-c");
      },
      play_sfx: (name) => AudioEngine.play(name),
      next_level: () => advanceToNextLevel(),
      respawn: () => {
        ent.x = ent.spawnX;
        ent.y = ent.spawnY;
        ent.vx = 0;
        ent.vy = 0;
        spawnParticles(ent.x + ent.w / 2, ent.y + ent.h / 2, "#38bdf8", 12);
      }
    };
  }

  function aabbOverlap(a, b) {
    return (
      a.x < b.x + b.w &&
      a.x + a.w > b.x &&
      a.y < b.y + b.h &&
      a.y + a.h > b.y
    );
  }

  function stepSimulation(dt) {
    if (!isPlaying || !runtimeState) return;
    const lvl = currentLevel();
    const grav = lvl.gravity ?? 980;
    const ents = runtimeState.entities;

    // 1. Update scripts
    for (const ent of ents) {
      if (ent.destroyed) continue;
      const comp = ent.compiled;
      if (comp && comp.updateFn) {
        try {
          comp.updateFn(dt, buildEntityApi(ent, ents));
        } catch (err) {
          logMsg(`Błąd w update() [${ent.name}]: ${err.message}`, "log-err");
          stopPlayMode();
          return;
        }
      }
    }

    // 2. Physics & solid collisions
    const solids = ents.filter(e => !e.destroyed && e.solid && e.tag !== "player" && e.tag !== "zombie");
    for (const ent of ents) {
      if (ent.destroyed) continue;
      if (ent.gravity) {
        ent.vy += grav * dt;
      }

      // Move X
      ent.x += ent.vx * dt;
      if (ent.solid) {
        for (const s of solids) {
          if (s.id === ent.id) continue;
          if (aabbOverlap(ent, s)) {
            if (ent.vx > 0) ent.x = s.x - ent.w;
            else if (ent.vx < 0) ent.x = s.x + s.w;
            ent.vx = 0;
          }
        }
      }

      // Move Y
      ent.y += ent.vy * dt;
      ent.onGround = false;
      if (ent.solid) {
        for (const s of solids) {
          if (s.id === ent.id) continue;
          if (aabbOverlap(ent, s)) {
            if (ent.vy > 0) {
              ent.y = s.y - ent.h;
              ent.vy = 0;
              ent.onGround = true;
            } else if (ent.vy < 0) {
              ent.y = s.y + s.h;
              ent.vy = 0;
            }
          }
        }
      }

      // Pit fall check
      if (ent.y > canvas.height + 120) {
        if (ent.tag === "player") {
          AudioEngine.play("hit");
          ent.x = ent.spawnX;
          ent.y = ent.spawnY;
          ent.vx = 0;
          ent.vy = 0;
          logMsg("Spadłeś w przepaść — respawn!", "log-warn");
        } else {
          ent.destroyed = true;
        }
      }
    }

    // 3. Bullets update & hit zombies
    for (const b of runtimeState.bullets) {
      b.x += b.vx * dt;
      b.y += b.vy * dt;
      b.life -= dt;
      for (const ent of ents) {
        if (ent.destroyed || ent.tag === "player" || ent.tag === "coin" || ent.tag === "portal") continue;
        if (aabbOverlap(b, ent)) {
          b.life = 0;
          spawnParticles(b.x, b.y, ent.color, 10);
          if (ent.compiled && ent.compiled.collisionFn) {
            try {
              ent.compiled.collisionFn("bullet", buildEntityApi(ent, ents));
            } catch (err) {
              logMsg(`Błąd w on_collision [${ent.name}]: ${err.message}`, "log-err");
            }
          }
        }
      }
    }
    runtimeState.bullets = runtimeState.bullets.filter(b => b.life > 0);

    // 4. Entity-to-entity collisions
    for (let i = 0; i < ents.length; i++) {
      const a = ents[i];
      if (a.destroyed) continue;
      for (let j = 0; j < ents.length; j++) {
        if (i === j) continue;
        const b = ents[j];
        if (b.destroyed) continue;
        if (aabbOverlap(a, b)) {
          if (a.compiled && a.compiled.collisionFn) {
            try {
              a.compiled.collisionFn(b.tag, buildEntityApi(a, ents));
            } catch (err) {
              logMsg(`Błąd kolizji [${a.name}]: ${err.message}`, "log-err");
            }
          }
        }
      }
    }

    // Cleanup destroyed
    runtimeState.entities = ents.filter(e => !e.destroyed);

    // 5. Particles
    for (const p of runtimeState.particles) {
      p.x += p.vx * dt;
      p.y += p.vy * dt;
      p.vy += 420 * dt;
      p.life -= dt;
    }
    runtimeState.particles = runtimeState.particles.filter(p => p.life > 0);

    // 6. Camera follow
    const player = runtimeState.entities.find(e => e.tag === "player");
    if (lvl.cameraFollow && player) {
      const targetCamX = Math.max(0, player.x + player.w / 2 - canvas.width * 0.38);
      runtimeState.camX += (targetCamX - runtimeState.camX) * Math.min(1, dt * 7);
    }

    keysPressed.clear();
  }

  // =========================================================================
  // 8. RENDERING (EDITOR & PLAY MODE)
  // =========================================================================
  function drawSprite(targetCtx, sprite, x, y, w, h) {
    if (!Array.isArray(sprite) || sprite.length !== 8) return;
    const cellW = w / 8;
    const cellH = h / 8;
    for (let r = 0; r < 8; r++) {
      for (let c = 0; c < 8; c++) {
        const col = sprite[r][c];
        if (col) {
          targetCtx.fillStyle = col;
          targetCtx.fillRect(
            Math.floor(x + c * cellW),
            Math.floor(y + r * cellH),
            Math.ceil(cellW),
            Math.ceil(cellH)
          );
        }
      }
    }
  }

  function renderFrame() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    const lvl = currentLevel();
    const camX = isPlaying && runtimeState ? runtimeState.camX : 0;
    const camY = isPlaying && runtimeState ? runtimeState.camY : 0;

    ctx.save();
    ctx.translate(-camX, -camY);

    // Background grid
    const gridSize = 40;
    const startX = Math.floor(camX / gridSize) * gridSize;
    const endX = camX + canvas.width + gridSize;
    ctx.strokeStyle = "rgba(148, 163, 184, 0.06)";
    ctx.lineWidth = 1;
    for (let gx = startX; gx <= endX; gx += gridSize) {
      ctx.beginPath();
      ctx.moveTo(gx, 0);
      ctx.lineTo(gx, canvas.height);
      ctx.stroke();
    }
    for (let gy = 0; gy <= canvas.height; gy += gridSize) {
      ctx.beginPath();
      ctx.moveTo(startX, gy);
      ctx.lineTo(endX, gy);
      ctx.stroke();
    }

    const listToDraw = isPlaying && runtimeState ? runtimeState.entities : lvl.objects;

    for (const obj of listToDraw) {
      if (obj.useSprite) {
        drawSprite(ctx, obj.sprite, obj.x, obj.y, obj.w, obj.h);
      } else {
        ctx.fillStyle = obj.color || "#38bdf8";
        ctx.fillRect(obj.x, obj.y, obj.w, obj.h);
      }

      // Special visual cues for spikes & portals
      if (obj.tag === "spike") {
        ctx.fillStyle = "#fca5a5";
        const teeth = Math.max(2, Math.floor(obj.w / 12));
        const tw = obj.w / teeth;
        for (let t = 0; t < teeth; t++) {
          ctx.beginPath();
          ctx.moveTo(obj.x + t * tw, obj.y + obj.h);
          ctx.lineTo(obj.x + t * tw + tw / 2, obj.y + 2);
          ctx.lineTo(obj.x + (t + 1) * tw, obj.y + obj.h);
          ctx.closePath();
          ctx.fill();
        }
      } else if (obj.tag === "portal" && !obj.useSprite) {
        ctx.strokeStyle = "#e879f9";
        ctx.lineWidth = 2;
        ctx.strokeRect(obj.x + 3, obj.y + 3, obj.w - 6, obj.h - 6);
      }

      // Selection outline in editor
      if (!isPlaying && obj.id === selectedId) {
        ctx.strokeStyle = "#38bdf8";
        ctx.lineWidth = 2;
        ctx.strokeRect(obj.x - 1, obj.y - 1, obj.w + 2, obj.h + 2);
      }
    }

    // Bullets
    if (isPlaying && runtimeState) {
      for (const b of runtimeState.bullets) {
        ctx.fillStyle = b.color;
        ctx.fillRect(b.x, b.y, b.w, b.h);
      }

      // Particles
      for (const p of runtimeState.particles) {
        ctx.globalAlpha = Math.max(0, p.life / p.maxLife);
        ctx.fillStyle = p.color;
        ctx.fillRect(p.x, p.y, p.size, p.size);
      }
      ctx.globalAlpha = 1;
    }

    ctx.restore();
  }

  // Dragging in editor
  let dragObj = null;
  let dragOffsetX = 0;
  let dragOffsetY = 0;
  let dragMoved = false;

  canvas.addEventListener("mousedown", (e) => {
    if (isPlaying) return;
    const rect = canvas.getBoundingClientRect();
    const scaleX = canvas.width / rect.width;
    const scaleY = canvas.height / rect.height;
    const mx = (e.clientX - rect.left) * scaleX;
    const my = (e.clientY - rect.top) * scaleY;

    const objs = currentLevel().objects;
    for (let i = objs.length - 1; i >= 0; i--) {
      const o = objs[i];
      if (mx >= o.x && mx <= o.x + o.w && my >= o.y && my <= o.y + o.h) {
        selectedId = o.id;
        dragObj = o;
        dragOffsetX = mx - o.x;
        dragOffsetY = my - o.y;
        dragMoved = false;
        renderHierarchy();
        renderInspector();
        return;
      }
    }
    selectedId = null;
    renderHierarchy();
    renderInspector();
  });

  window.addEventListener("mousemove", (e) => {
    if (!dragObj || isPlaying) return;
    if (!dragMoved) {
      pushUndo();
      dragMoved = true;
    }
    const rect = canvas.getBoundingClientRect();
    const scaleX = canvas.width / rect.width;
    const scaleY = canvas.height / rect.height;
    let nx = (e.clientX - rect.left) * scaleX - dragOffsetX;
    let ny = (e.clientY - rect.top) * scaleY - dragOffsetY;

    if (e.shiftKey) {
      nx = Math.round(nx / 20) * 20;
      ny = Math.round(ny / 20) * 20;
    }

    dragObj.x = Math.round(nx);
    dragObj.y = Math.round(ny);
    renderInspector();
  });

  window.addEventListener("mouseup", () => {
    dragObj = null;
    dragMoved = false;
  });

  // Main loop
  let lastTime = performance.now();
  function mainLoop(now) {
    const dt = Math.min(0.05, (now - lastTime) / 1000);
    lastTime = now;
    stepSimulation(dt);
    renderFrame();
    requestAnimationFrame(mainLoop);
  }
  requestAnimationFrame(mainLoop);

  // =========================================================================
  // 9. HIERARCHY & INSPECTOR UI
  // =========================================================================
  function renderHierarchy() {
    const listEl = document.getElementById("object-list");
    const objs = currentLevel().objects;
    document.getElementById("objCountBadge").textContent = String(objs.length);
    listEl.innerHTML = "";

    for (const obj of objs) {
      const row = document.createElement("div");
      row.className = "obj-item" + (obj.id === selectedId ? " selected" : "");
      row.innerHTML = `
        <div class="obj-item-left">
          <span class="color-dot" style="background:${obj.color}"></span>
          <span>${escapeHtml(obj.name)}</span>
        </div>
        <span class="obj-tag-pill">${escapeHtml(obj.tag)}</span>
      `;
      row.addEventListener("click", () => {
        selectedId = obj.id;
        renderHierarchy();
        renderInspector();
      });
      listEl.appendChild(row);
    }
  }

  function escapeHtml(str) {
    return String(str)
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;");
  }

  document.querySelectorAll(".tab-btn").forEach(btn => {
    btn.addEventListener("click", () => {
      document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      activeTab = btn.dataset.tab;
      renderInspector();
    });
  });

  function renderInspector() {
    const box = document.getElementById("inspector-content");
    const lvl = currentLevel();
    const obj = getSelectedObject();

    if (!obj) {
      box.innerHTML = `
        <div class="section-box">
          <div class="section-title">Ustawienia Poziomu</div>
          <div class="field">
            <label>Grawitacja (px/s²)</label>
            <input type="number" id="lvlGravityInput" value="${lvl.gravity}">
          </div>
          <label class="checkbox-row">
            <input type="checkbox" id="lvlCamInput" ${lvl.cameraFollow ? "checked" : ""}>
            Podążająca kamera za graczem
          </label>
          <p style="font-size:11.5px;color:var(--text-muted);margin-top:4px;">
            Kliknij obiekt na scenie lub wybierz go z listy po lewej, aby edytować jego właściwości, sprite 8×8, zdarzenia lub kod C99.
          </p>
        </div>
      `;
      document.getElementById("lvlGravityInput").addEventListener("change", (e) => {
        pushUndo();
        lvl.gravity = Number(e.target.value) || 0;
      });
      document.getElementById("lvlCamInput").addEventListener("change", (e) => {
        pushUndo();
        lvl.cameraFollow = e.target.checked;
      });
      return;
    }

    if (activeTab === "props") {
      box.innerHTML = `
        <div class="section-box">
          <div class="section-title">
            <span>Tożsamość</span>
            <button id="btnDelObj" class="btn-danger" style="padding:2px 7px;font-size:10px;">Usuń</button>
          </div>
          <div class="grid-2">
            <div class="field">
              <label>Nazwa</label>
              <input type="text" id="propName" value="${escapeHtml(obj.name)}">
            </div>
            <div class="field">
              <label>Tag</label>
              <select id="propTag">
                ${["player", "zombie", "wall", "coin", "spike", "portal", "custom"].map(t =>
                  `<option value="${t}" ${obj.tag === t ? "selected" : ""}>${t}</option>`
                ).join("")}
              </select>
            </div>
          </div>
        </div>

        <div class="section-box">
          <div class="section-title">Transformacja &amp; Wygląd</div>
          <div class="grid-2">
            <div class="field"><label>Pozycja X</label><input type="number" id="propX" value="${obj.x}"></div>
            <div class="field"><label>Pozycja Y</label><input type="number" id="propY" value="${obj.y}"></div>
            <div class="field"><label>Szerokość</label><input type="number" id="propW" value="${obj.w}"></div>
            <div class="field"><label>Wysokość</label><input type="number" id="propH" value="${obj.h}"></div>
          </div>
          <div class="field">
            <label>Kolor bazowy</label>
            <input type="color" id="propColor" value="${obj.color}">
          </div>
        </div>

        <div class="section-box">
          <div class="section-title">Fizyka i Scena</div>
          <label class="checkbox-row">
            <input type="checkbox" id="propGravity" ${obj.gravity ? "checked" : ""}>
            Podlega grawitacji
          </label>
          <label class="checkbox-row">
            <input type="checkbox" id="propSolid" ${obj.solid ? "checked" : ""}>
            Bryła stała (kolizje blokujące)
          </label>
          <div class="field" style="margin-top:4px;">
            <label>Grawitacja poziomu (px/s²)</label>
            <input type="number" id="lvlGravityInline" value="${lvl.gravity}">
          </div>
          <label class="checkbox-row">
            <input type="checkbox" id="lvlCamInline" ${lvl.cameraFollow ? "checked" : ""}>
            Podążająca kamera za graczem
          </label>
        </div>
      `;

      const bindNum = (id, key) => {
        document.getElementById(id).addEventListener("change", (e) => {
          pushUndo();
          obj[key] = Number(e.target.value) || 0;
        });
      };

      document.getElementById("propName").addEventListener("input", (e) => {
        obj.name = e.target.value;
        renderHierarchy();
      });
      document.getElementById("propTag").addEventListener("change", (e) => {
        pushUndo();
        obj.tag = e.target.value;
        renderHierarchy();
      });
      bindNum("propX", "x");
      bindNum("propY", "y");
      bindNum("propW", "w");
      bindNum("propH", "h");

      document.getElementById("propColor").addEventListener("input", (e) => {
        obj.color = e.target.value;
        renderHierarchy();
      });
      document.getElementById("propGravity").addEventListener("change", (e) => {
        pushUndo();
        obj.gravity = e.target.checked;
      });
      document.getElementById("propSolid").addEventListener("change", (e) => {
        pushUndo();
        obj.solid = e.target.checked;
      });
      document.getElementById("lvlGravityInline").addEventListener("change", (e) => {
        pushUndo();
        lvl.gravity = Number(e.target.value) || 0;
      });
      document.getElementById("lvlCamInline").addEventListener("change", (e) => {
        pushUndo();
        lvl.cameraFollow = e.target.checked;
      });
      document.getElementById("btnDelObj").addEventListener("click", deleteSelected);
    }

    else if (activeTab === "sprite") {
      const swatches = [
        "#38bdf8", "#22c55e", "#facc15", "#ef4444", "#a855f7", "#f97316",
        "#ffffff", "#94a3b8", "#334155", "#ec4899", "#14b8a6", "#0ea5e9"
      ];
      box.innerHTML = `
        <div class="section-box">
          <div class="section-title">Edytor Pixel Art 8×8</div>
          <label class="checkbox-row">
            <input type="checkbox" id="useSpriteChk" ${obj.useSprite ? "checked" : ""}>
            Używaj grafiki 8×8 zamiast prostokąta
          </label>
          <div class="sprite-workspace">
            <canvas id="spriteGridCanvas" width="160" height="160"></canvas>
            <div class="sprite-controls">
              <div class="palette-grid">
                ${swatches.map(c =>
                  `<div class="swatch ${!spriteEraser && spriteBrushColor === c ? "active" : ""}" data-col="${c}" style="background:${c}"></div>`
                ).join("")}
              </div>
              <button id="btnEraserToggle" style="justify-content:center;font-size:11px;">
                ${spriteEraser ? "✏ Pędzel" : "🧹 Gumka"}
              </button>
              <div class="grid-2">
                <button id="presetHero" style="font-size:11px;justify-content:center;">Hero</button>
                <button id="presetZombie" style="font-size:11px;justify-content:center;">Zombie</button>
                <button id="presetCoin" style="font-size:11px;justify-content:center;">Moneta</button>
                <button id="presetClear" style="font-size:11px;justify-content:center;">Wyczyść</button>
              </div>
              <label style="font-size:11px;color:var(--text-muted);cursor:pointer;margin-top:2px;">
                <span class="kbd">Wgraj PNG/JPG</span>
                <input type="file" id="spriteUploadInput" accept="image/*" style="display:none">
              </label>
            </div>
          </div>
        </div>
      `;

      document.getElementById("useSpriteChk").addEventListener("change", (e) => {
        pushUndo();
        obj.useSprite = e.target.checked;
      });

      const sCanvas = document.getElementById("spriteGridCanvas");
      const sCtx = sCanvas.getContext("2d");
      obj.sprite = cloneSprite(obj.sprite);

      function drawSpriteEditor() {
        sCtx.clearRect(0, 0, 160, 160);
        const cell = 20;
        for (let r = 0; r < 8; r++) {
          for (let c = 0; c < 8; c++) {
            const col = obj.sprite[r][c];
            if (col) {
              sCtx.fillStyle = col;
              sCtx.fillRect(c * cell, r * cell, cell, cell);
            }
            sCtx.strokeStyle = "rgba(255,255,255,0.12)";
            sCtx.strokeRect(c * cell, r * cell, cell, cell);
          }
        }
      }
      drawSpriteEditor();

      function paintCellAt(evt) {
        const rect = sCanvas.getBoundingClientRect();
        const c = Math.floor(((evt.clientX - rect.left) / rect.width) * 8);
        const r = Math.floor(((evt.clientY - rect.top) / rect.height) * 8);
        if (r >= 0 && r < 8 && c >= 0 && c < 8) {
          obj.sprite[r][c] = spriteEraser ? "" : spriteBrushColor;
          obj.useSprite = true;
          document.getElementById("useSpriteChk").checked = true;
          drawSpriteEditor();
        }
      }

      sCanvas.addEventListener("mousedown", (e) => {
        pushUndo();
        spritePainting = true;
        paintCellAt(e);
      });
      window.addEventListener("mousemove", (e) => {
        if (spritePainting && activeTab === "sprite") paintCellAt(e);
      });
      window.addEventListener("mouseup", () => {
        spritePainting = false;
      });

      box.querySelectorAll(".swatch").forEach(sw => {
        sw.addEventListener("click", () => {
          spriteEraser = false;
          spriteBrushColor = sw.dataset.col;
          renderInspector();
        });
      });

      document.getElementById("btnEraserToggle").addEventListener("click", () => {
        spriteEraser = !spriteEraser;
        renderInspector();
      });

      document.getElementById("presetHero").addEventListener("click", () => {
        pushUndo();
        obj.sprite = presetToMatrix("hero", "#38bdf8");
        obj.useSprite = true;
        renderInspector();
      });
      document.getElementById("presetZombie").addEventListener("click", () => {
        pushUndo();
        obj.sprite = presetToMatrix("zombie", "#22c55e");
        obj.useSprite = true;
        renderInspector();
      });
      document.getElementById("presetCoin").addEventListener("click", () => {
        pushUndo();
        obj.sprite = presetToMatrix("coin", "#facc15");
        obj.useSprite = true;
        renderInspector();
      });
      document.getElementById("presetClear").addEventListener("click", () => {
        pushUndo();
        obj.sprite = presetToMatrix("empty");
        renderInspector();
      });

      document.getElementById("spriteUploadInput").addEventListener("change", (e) => {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          const img = new Image();
          img.onload = () => {
            pushUndo();
            const tmp = document.createElement("canvas");
            tmp.width = 8;
            tmp.height = 8;
            const tctx = tmp.getContext("2d");
            tctx.clearRect(0, 0, 8, 8);
            tctx.drawImage(img, 0, 0, 8, 8);
            const data = tctx.getImageData(0, 0, 8, 8).data;
            const mat = Array.from({ length: 8 }, () => Array(8).fill(""));
            for (let r = 0; r < 8; r++) {
              for (let c = 0; c < 8; c++) {
                const idx = (r * 8 + c) * 4;
                const a = data[idx + 3];
                if (a > 90) {
                  const hex = "#" + [data[idx], data[idx + 1], data[idx + 2]]
                    .map(v => v.toString(16).padStart(2, "0")).join("");
                  mat[r][c] = hex;
                }
              }
            }
            obj.sprite = mat;
            obj.useSprite = true;
            renderInspector();
            logMsg(`Wgrano grafikę "${file.name}" jako sprite 8×8.`, "log-ok");
          };
          img.src = ev.target.result;
        };
        reader.readAsDataURL(file);
      });
    }

    else if (activeTab === "events") {
      box.innerHTML = `
        <div class="section-box">
          <div class="section-title">
            <span>Zdarzenia wizualne</span>
            <button id="btnAddEvent" style="padding:2px 7px;font-size:10px;">+ Zdarzenie</button>
          </div>
          <div id="eventsContainer"></div>
        </div>
      `;

      const evContainer = document.getElementById("eventsContainer");
      obj.events.forEach((ev, idx) => {
        const card = document.createElement("div");
        card.className = "event-card";
        card.innerHTML = `
          <div class="event-row">
            <span>Gdy kolizja z tagiem:</span>
            <input type="text" class="ev-tag" value="${escapeHtml(ev.otherTag || "player")}" style="width:90px;">
            <button class="btn-danger ev-del" style="margin-left:auto;padding:2px 6px;font-size:10px;">✕</button>
          </div>
          <div class="event-row">
            <span>Akcja:</span>
            <select class="ev-action">
              <option value="add_score" ${ev.action === "add_score" ? "selected" : ""}>Dodaj punkty</option>
              <option value="destroy_self" ${ev.action === "destroy_self" ? "selected" : ""}>Usuń ten obiekt</option>
              <option value="next_level" ${ev.action === "next_level" ? "selected" : ""}>Następny poziom</option>
              <option value="respawn" ${ev.action === "respawn" ? "selected" : ""}>Respawn</option>
            </select>
            <input type="number" class="ev-val" value="${ev.value ?? 10}" style="width:68px;">
          </div>
        `;
        card.querySelector(".ev-tag").addEventListener("change", (e) => {
          pushUndo();
          obj.events[idx].otherTag = e.target.value;
        });
        card.querySelector(".ev-action").addEventListener("change", (e) => {
          pushUndo();
          obj.events[idx].action = e.target.value;
        });
        card.querySelector(".ev-val").addEventListener("change", (e) => {
          pushUndo();
          obj.events[idx].value = Number(e.target.value) || 0;
        });
        card.querySelector(".ev-del").addEventListener("click", () => {
          pushUndo();
          obj.events.splice(idx, 1);
          renderInspector();
        });
        evContainer.appendChild(card);
      });

      document.getElementById("btnAddEvent").addEventListener("click", () => {
        pushUndo();
        obj.events.push({ otherTag: "player", action: "add_score", value: 10 });
        renderInspector();
      });
    }

    else if (activeTab === "code") {
      box.innerHTML = `
        <div class="section-box">
          <div class="section-title">
            <span>Skrypt C99 (${escapeHtml(obj.name)})</span>
            <button id="btnCompileCheck" style="padding:2px 7px;font-size:10px;">Sprawdź C</button>
          </div>
          <textarea class="code-editor" id="cCodeTextarea" spellcheck="false">${escapeHtml(obj.cCode || "")}</textarea>
          <div class="c-api-help">
            Funkcje C99: update(float dt), on_collision(char* other_tag),
            move(dx,dy), set_pos(x,y), set_vel(vx,vy), jump(f),
            key_down("KeyD"), key_pressed("Space"), spawn_bullet(vx,vy),
            add_score(n), destroy_self(), play_sfx("coin"), next_level(), respawn(), print("...").
          </div>
        </div>
      `;

      const ta = document.getElementById("cCodeTextarea");
      ta.addEventListener("input", (e) => {
        obj.cCode = e.target.value;
      });
      ta.addEventListener("keydown", (e) => {
        if (e.key === "Tab") {
          e.preventDefault();
          const start = ta.selectionStart;
          const end = ta.selectionEnd;
          ta.value = ta.value.substring(0, start) + "  " + ta.value.substring(end);
          ta.selectionStart = ta.selectionEnd = start + 2;
          obj.cCode = ta.value;
        }
      });

      document.getElementById("btnCompileCheck").addEventListener("click", () => {
        const res = compileZombieC(obj.cCode, obj.name);
        if (res.error) {
          logMsg(res.error, "log-err");
        } else {
          logMsg(`Kompilacja C99 dla "${obj.name}" zakończona pomyślnie!`, "log-ok");
        }
      });
    }
  }

  // =========================================================================
  // 10. OBJECT CREATION, DUPLICATION, DELETION & LEVELS
  // =========================================================================
  function addPresetObject(preset) {
    if (isPlaying) stopPlayMode();
    pushUndo();
    const lvl = currentLevel();
    const offset = (lvl.objects.length % 6) * 18;
    let newObj;

    if (preset === "player") {
      newObj = makeObj({
        name: "Gracz", tag: "player", x: 120 + offset, y: 200, w: 34, h: 42,
        color: "#38bdf8", gravity: true, solid: true,
        useSprite: true, sprite: presetToMatrix("hero", "#38bdf8")
      });
    } else if (preset === "zombie") {
      newObj = makeObj({
        name: "Zombie", tag: "zombie", x: 360 + offset, y: 200, w: 34, h: 42,
        color: "#22c55e", gravity: true, solid: true,
        useSprite: true, sprite: presetToMatrix("zombie", "#22c55e")
      });
    } else if (preset === "coin") {
      newObj = makeObj({
        name: "Moneta", tag: "coin", x: 260 + offset, y: 220, w: 22, h: 22,
        color: "#facc15", gravity: false, solid: false,
        useSprite: true, sprite: presetToMatrix("coin", "#facc15")
      });
    } else if (preset === "spike") {
      newObj = makeObj({
        name: "Kolce", tag: "spike", x: 320 + offset, y: 380, w: 56, h: 20,
        color: "#ef4444", gravity: false, solid: false
      });
    } else if (preset === "portal") {
      newObj = makeObj({
        name: "Portal", tag: "portal", x: 640 + offset, y: 260, w: 42, h: 64,
        color: "#a855f7", gravity: false, solid: false,
        useSprite: true, sprite: presetToMatrix("portal", "#c084fc")
      });
    } else {
      newObj = makeObj({
        name: "Platforma", tag: "wall", x: 200 + offset, y: 340, w: 140, h: 28,
        color: "#334155", gravity: false, solid: true
      });
    }

    lvl.objects.push(newObj);
    selectedId = newObj.id;
    refreshAllUI();
    logMsg(`Dodano obiekt: "${newObj.name}" (${newObj.tag}).`, "log-info");
  }

  function duplicateSelected() {
    const obj = getSelectedObject();
    if (!obj || isPlaying) return;
    pushUndo();
    const copy = makeObj({
      ...JSON.parse(JSON.stringify(obj)),
      id: genId(obj.tag),
      name: `${obj.name} (kopia)`,
      x: obj.x + 24,
      y: obj.y - 16
    });
    currentLevel().objects.push(copy);
    selectedId = copy.id;
    refreshAllUI();
    logMsg(`Zduplikowano obiekt "${obj.name}".`, "log-info");
  }

  function deleteSelected() {
    if (!selectedId || isPlaying) return;
    const objs = currentLevel().objects;
    const idx = objs.findIndex(o => o.id === selectedId);
    if (idx === -1) return;
    pushUndo();
    const removed = objs.splice(idx, 1)[0];
    selectedId = objs.length ? objs[Math.max(0, idx - 1)].id : null;
    refreshAllUI();
    logMsg(`Usunięto obiekt "${removed.name}".`, "log-info");
  }

  document.getElementById("addPlayer").addEventListener("click", () => addPresetObject("player"));
  document.getElementById("addZombie").addEventListener("click", () => addPresetObject("zombie"));
  document.getElementById("addWall").addEventListener("click", () => addPresetObject("wall"));
  document.getElementById("addCoin").addEventListener("click", () => addPresetObject("coin"));
  document.getElementById("addSpike").addEventListener("click", () => addPresetObject("spike"));
  document.getElementById("addPortal").addEventListener("click", () => addPresetObject("portal"));

  // Levels UI
  function renderLevelSelect() {
    const sel = document.getElementById("levelSelect");
    sel.innerHTML = "";
    project.levels.forEach((lvl, idx) => {
      const opt = document.createElement("option");
      opt.value = String(idx);
      opt.textContent = `${idx + 1}. ${lvl.name}`;
      if (idx === project.activeLevelIndex) opt.selected = true;
      sel.appendChild(opt);
    });
  }

  document.getElementById("levelSelect").addEventListener("change", (e) => {
    if (isPlaying) stopPlayMode();
    project.activeLevelIndex = Number(e.target.value) || 0;
    ensureSelectionValid();
    refreshAllUI();
  });

  document.getElementById("btnAddLevel").addEventListener("click", () => {
    if (isPlaying) stopPlayMode();
    pushUndo();
    const idx = project.levels.length + 1;
    project.levels.push({
      name: `Poziom ${idx}`,
      gravity: 980,
      cameraFollow: true,
      objects: [
        makeObj({ name: "Podłoga", tag: "wall", x: 60, y: 400, w: 680, h: 40, color: "#334155", solid: true }),
        makeObj({ name: "Gracz", tag: "player", x: 100, y: 330, w: 34, h: 42, color: "#38bdf8", gravity: true, solid: true, useSprite: true, sprite: presetToMatrix("hero", "#38bdf8") })
      ]
    });
    project.activeLevelIndex = project.levels.length - 1;
    ensureSelectionValid();
    refreshAllUI();
    logMsg(`Utworzono nowy poziom: "Poziom ${idx}".`, "log-ok");
  });

  document.getElementById("btnRenameLevel").addEventListener("click", () => {
    const lvl = currentLevel();
    const nextName = prompt("Nowa nazwa poziomu:", lvl.name);
    if (nextName && nextName.trim()) {
      pushUndo();
      lvl.name = nextName.trim();
      renderLevelSelect();
    }
  });

  // Top bar actions
  document.getElementById("btnPlay").addEventListener("click", () => {
    if (isPlaying) stopPlayMode();
    else startPlayMode();
  });

  document.getElementById("btnUndo").addEventListener("click", undo);
  document.getElementById("btnRedo").addEventListener("click", redo);

  document.getElementById("btnAudio").addEventListener("click", () => {
    AudioEngine.enabled = !AudioEngine.enabled;
    document.getElementById("btnAudio").textContent = AudioEngine.enabled ? "🔊 SFX" : "🔇 Muted";
    document.getElementById("hudAudioStatus").textContent = AudioEngine.enabled ? "🔊 SFX: ON" : "🔇 SFX: OFF";
  });

  // JSON Save / Load
  document.getElementById("btnSaveJson").addEventListener("click", () => {
    const blob = new Blob([JSON.stringify(project, null, 2)], { type: "application/json" });
    downloadBlob(blob, "zombie-engine-v00.3-project.json");
    logMsg("Zapisano projekt do pliku JSON.", "log-ok");
  });

  document.getElementById("btnLoadJson").addEventListener("click", () => {
    document.getElementById("jsonFileInput").click();
  });

  document.getElementById("jsonFileInput").addEventListener("change", (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (ev) => {
      try {
        const parsed = JSON.parse(ev.target.result);
        if (!Array.isArray(parsed.levels) || parsed.levels.length === 0) {
          throw new Error("Brak poziomów w pliku JSON.");
        }
        pushUndo();
        project = {
          version: "00.3",
          activeLevelIndex: Math.min(parsed.activeLevelIndex || 0, parsed.levels.length - 1),
          levels: parsed.levels.map(l => ({
            name: l.name || "Poziom",
            gravity: l.gravity ?? 980,
            cameraFollow: l.cameraFollow ?? true,
            objects: (l.objects || []).map(o => makeObj(o))
          }))
        };
        ensureSelectionValid();
        refreshAllUI();
        logMsg(`Wczytano projekt z pliku "${file.name}".`, "log-ok");
      } catch (err) {
        logMsg(`Błąd wczytywania JSON: ${err.message}`, "log-err");
      }
    };
    reader.readAsText(file);
    e.target.value = "";
  });

  // Export Standalone Multi-Level HTML Game
  document.getElementById("btnExportHtml").addEventListener("click", () => {
    const payload = JSON.stringify(project);
    const standaloneHtml = `<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gra wyeksportowana z ZombieEngine v00.3</title>
<style>
  body { margin:0; background:#0b0e14; color:#e2e8f0; font-family:system-ui,sans-serif; display:flex; flex-direction:column; align-items:center; justify-content:center; min-height:100vh; gap:10px; }
  canvas { background:#121726; border:1px solid #2a3042; border-radius:8px; max-width:96vw; max-height:82vh; }
  .hud { font-size:14px; display:flex; gap:18px; }
</style>
</head>
<body>
  <div class="hud">
    <div>Punkty: <strong id="score">0</strong></div>
    <div>Poziom: <strong id="lvl">1</strong></div>
    <div>Sterowanie: WASD / Strzałki + Spacja + F</div>
  </div>
  <canvas id="c" width="840" height="480"></canvas>
<script>
const PROJECT = ${payload};
const canvas = document.getElementById("c");
const ctx = canvas.getContext("2d");
const keys = new Set(), pressed = new Set();
window.addEventListener("keydown", e => {
  if (["ArrowUp","ArrowDown","ArrowLeft","ArrowRight","Space"].includes(e.code)) e.preventDefault();
  if (!keys.has(e.code)) pressed.add(e.code);
  keys.add(e.code);
});
window.addEventListener("keyup", e => keys.delete(e.code));

let levelIdx = PROJECT.activeLevelIndex || 0;
let score = 0, entities = [], bullets = [], particles = [], camX = 0, transitioning = false;

function spawnFx(x, y, color, n=8) {
  for (let i=0; i<n; i++) {
    const a = Math.random()*Math.PI*2, sp = 50+Math.random()*160;
    particles.push({ x, y, vx:Math.cos(a)*sp, vy:Math.sin(a)*sp-30, life:0.35, max:0.35, s:4, color });
  }
}

function compileC(code) {
  if (!code || !code.trim()) return {};
  const u = code.match(/void\\s+update\\s*\\(\\s*float\\s+(\\w+)\\s*\\)\\s*\\{([\\s\\S]*)\\}/);
  const col = code.match(/void\\s+on_collision\\s*\\(\\s*char\\s*\\*\\s*(\\w+)\\s*\\)\\s*\\{([\\s\\S]*)\\}/);
  let top = code;
  if (u) top = top.replace(u[0], "");
  if (col) top = top.replace(col[0], "");
  const tr = s => s.replace(/\\/\\/.*$/gm,"").replace(/\\b(int|float|double|bool|char\\s*\\*)\\s+/g,"let ");
  const topJs = tr(top);
  return {
    upd: u ? new Function(topJs + "\\nreturn function(" + u[1] + ", api){ const {move,set_pos,set_vel,set_vel_x,set_vel_y,jump,key_down,key_pressed,spawn_bullet,add_score,destroy_self,set_color,print,play_sfx,next_level,respawn}=api;\\n" + tr(u[2]) + "\\n};")() : null,
    col: col ? new Function(topJs + "\\nreturn function(" + col[1] + ", api){ const {move,set_pos,set_vel,set_vel_x,set_vel_y,jump,key_down,key_pressed,spawn_bullet,add_score,destroy_self,set_color,print,play_sfx,next_level,respawn}=api;\\n" + tr(col[2]) + "\\n};")() : null
  };
}

function loadLevel(idx) {
  const lvl = PROJECT.levels[idx];
  if (!lvl) return;
  document.getElementById("lvl").textContent = String(idx + 1);
  transitioning = false;
  bullets = []; particles = [];
  entities = (lvl.objects || []).map(o => ({
    ...o, vx:0, vy:0, onGround:false, spawnX:o.x, spawnY:o.y, destroyed:false, fn:compileC(o.cCode)
  }));
  const p = entities.find(e => e.tag === "player");
  camX = p ? Math.max(0, p.x - canvas.width * 0.35) : 0;
}

function makeApi(ent) {
  return {
    move:(dx,dy)=>{ent.x+=dx;ent.y+=dy;},
    set_pos:(x,y)=>{ent.x=x;ent.y=y;},
    set_vel:(vx,vy)=>{ent.vx=vx;ent.vy=vy;},
    set_vel_x:(vx)=>{ent.vx=vx;},
    set_vel_y:(vy)=>{ent.vy=vy;},
    jump:(f=450)=>{if(ent.onGround){ent.vy=-f;ent.onGround=false;}},
    key_down:(c)=>keys.has(c),
    key_pressed:(c)=>pressed.has(c),
    spawn_bullet:(vx=500,vy=0)=>{
      const bx = vx>=0 ? ent.x+ent.w+4 : ent.x-16;
      bullets.push({x:bx,y:ent.y+ent.h*0.45,w:12,h:6,vx,vy,color:"#38bdf8",life:1.8});
    },
    add_score:(n=10)=>{score+=n;document.getElementById("score").textContent=String(score);},
    destroy_self:()=>{ent.destroyed=true;spawnFx(ent.x+ent.w/2,ent.y+ent.h/2,ent.color,12);},
    set_color:(hex)=>{ent.color=hex;},
    print:(m)=>console.log("[C]",m),
    play_sfx:()=>{},
    next_level:()=>{
      if(transitioning)return; transitioning=true;
      if(levelIdx+1<PROJECT.levels.length){levelIdx++;loadLevel(levelIdx);}
      else {alert("Koniec gry! Wynik: "+score);levelIdx=0;score=0;document.getElementById("score").textContent="0";loadLevel(0);}
    },
    respawn:()=>{ent.x=ent.spawnX;ent.y=ent.spawnY;ent.vx=0;ent.vy=0;}
  };
}

const hit = (a,b) => a.x<b.x+b.w && a.x+a.w>b.x && a.y<b.y+b.h && a.y+a.h>b.y;
function drawSp(sp,x,y,w,h){
  if(!Array.isArray(sp)||sp.length!==8)return;
  const cw=w/8,ch=h/8;
  for(let r=0;r<8;r++)for(let c=0;c<8;c++)if(sp[r][c]){ctx.fillStyle=sp[r][c];ctx.fillRect(x+c*cw,y+r*ch,Math.ceil(cw),Math.ceil(ch));}
}

loadLevel(levelIdx);
let last = performance.now();
function loop(now){
  const dt = Math.min(0.05,(now-last)/1000); last=now;
  const lvl = PROJECT.levels[levelIdx];
  for(const e of entities) if(!e.destroyed && e.fn.upd) e.fn.upd(dt, makeApi(e));
  const solids = entities.filter(e=>!e.destroyed && e.solid && e.tag!=="player" && e.tag!=="zombie");
  for(const e of entities){
    if(e.destroyed)continue;
    if(e.gravity) e.vy += (lvl.gravity??980)*dt;
    e.x += e.vx*dt;
    if(e.solid) for(const s of solids) if(s.id!==e.id && hit(e,s)){if(e.vx>0)e.x=s.x-e.w;else if(e.vx<0)e.x=s.x+s.w;e.vx=0;}
    e.y += e.vy*dt; e.onGround=false;
    if(e.solid) for(const s of solids) if(s.id!==e.id && hit(e,s)){if(e.vy>0){e.y=s.y-e.h;e.vy=0;e.onGround=true;}else if(e.vy<0){e.y=s.y+s.h;e.vy=0;}}
    if(e.y>canvas.height+120){if(e.tag==="player"){e.x=e.spawnX;e.y=e.spawnY;e.vx=0;e.vy=0;}else e.destroyed=true;}
  }
  for(const b of bullets){
    b.x+=b.vx*dt;b.y+=b.vy*dt;b.life-=dt;
    for(const e of entities) if(!e.destroyed && e.tag!=="player" && e.tag!=="coin" && e.tag!=="portal" && hit(b,e)){b.life=0;if(e.fn.col)e.fn.col("bullet",makeApi(e));}
  }
  bullets = bullets.filter(b=>b.life>0);
  for(let i=0;i<entities.length;i++) for(let j=0;j<entities.length;j++) if(i!==j && !entities[i].destroyed && !entities[j].destroyed && hit(entities[i],entities[j])) if(entities[i].fn.col) entities[i].fn.col(entities[j].tag,makeApi(entities[i]));
  entities = entities.filter(e=>!e.destroyed);
  particles.forEach(p=>{p.x+=p.vx*dt;p.y+=p.vy*dt;p.vy+=420*dt;p.life-=dt;});
  particles = particles.filter(p=>p.life>0);
  const pl = entities.find(e=>e.tag==="player");
  if(lvl.cameraFollow && pl) camX += (Math.max(0,pl.x+pl.w/2-canvas.width*0.38)-camX)*Math.min(1,dt*7);
  pressed.clear();

  ctx.clearRect(0,0,canvas.width,canvas.height);
  ctx.save(); ctx.translate(-camX,0);
  for(const e of entities){
    if(e.useSprite) drawSp(e.sprite,e.x,e.y,e.w,e.h);
    else {ctx.fillStyle=e.color;ctx.fillRect(e.x,e.y,e.w,e.h);}
  }
  for(const b of bullets){ctx.fillStyle=b.color;ctx.fillRect(b.x,b.y,b.w,b.h);}
  for(const p of particles){ctx.globalAlpha=Math.max(0,p.life/p.max);ctx.fillStyle=p.color;ctx.fillRect(p.x,p.y,p.s,p.s);}
  ctx.globalAlpha=1; ctx.restore();
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
<\\/script></body></html>`;
    const blob = new Blob([standaloneHtml], { type: "text/html" });
    downloadBlob(blob, "zombie-engine-v00.3-game.html");
    logMsg("Wyeksportowano samodzielną grę HTML (wersja v00.3).", "log-ok");
  });

  function downloadBlob(blob, filename) {
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = filename;
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
  }

  // Modal shortcuts
  const modal = document.getElementById("shortcutsModal");
  document.getElementById("btnShortcuts").addEventListener("click", () => modal.classList.add("open"));
  document.getElementById("btnCloseModal").addEventListener("click", () => modal.classList.remove("open"));
  modal.addEventListener("click", (e) => {
    if (e.target === modal) modal.classList.remove("open");
  });

  function refreshAllUI() {
    renderLevelSelect();
    renderHierarchy();
    renderInspector();
    updateUndoRedoButtons();
  }

  // Boot
  refreshAllUI();
  logMsg("ZombieEngine v00.3 gotowy! Wybierz poziom, edytuj scenę i kliknij GRAJ.", "log-ok");
})();
</script>
</body>
</html>
"""

with open("zombie-engine-v00.3.html", "w", encoding="utf-8") as f:
    f.write(html_content)

print("Saved zombie-engine-v00.3.html, bytes:", len(html_content))
