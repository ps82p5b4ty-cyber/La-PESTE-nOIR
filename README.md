index.html
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>La Peste Noire — Mobile</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body {
    overflow: hidden; font-family: 'Georgia', serif;
    background: #000; color: #d4c5a0;
    width: 100vw; height: 100vh; height: 100dvh;
    touch-action: none; user-select: none;
    -webkit-user-select: none;
  }
  canvas { display: block; touch-action: none; }

  /* Загрузка */
  #loading {
    position: fixed; inset: 0; background: #0a0605;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    z-index: 3000; color: #8b7355;
    padding: 20px;
  }
  #loading h2 { font-size: 24px; letter-spacing: 4px; margin-bottom: 16px; color: #a68b5b; text-align: center; }
  #loading p { font-size: 14px; text-align: center; }
  #loading .bar {
    width: 80%; max-width: 280px; height: 4px; background: #2a2018;
    border-radius: 2px; overflow: hidden; margin-top: 20px;
  }
  #loading .fill { height: 100%; width: 0%; background: #8b7355; transition: width 0.3s; }

  /* Старт */
  #startScreen {
    position: fixed; inset: 0;
    background: radial-gradient(ellipse at 50% 40%, #1a0f08, #000 70%);
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    z-index: 2000; padding: 20px; text-align: center;
  }
  #startScreen h1 {
    font-size: clamp(32px, 9vw, 52px); letter-spacing: 4px;
    color: #a68b5b; text-shadow: 0 0 30px #6b4f2a;
    margin-bottom: 8px; font-weight: normal;
  }
  #startScreen h3 {
    font-size: clamp(12px, 3.5vw, 16px); letter-spacing: 6px;
    color: #6b5a3f; margin-bottom: 30px;
    font-weight: normal; font-style: italic;
  }
  #startScreen p { font-size: clamp(12px, 3.5vw, 15px); color: #8b7355; margin: 6px 0; line-height: 1.5; }
  #startScreen .btn {
    margin-top: 30px; padding: 16px 40px;
    border: 1px solid #6b4f2a; color: #a68b5b;
    font-size: clamp(14px, 4vw, 18px); letter-spacing: 4px;
    background: transparent; cursor: pointer;
    transition: all 0.4s; font-family: inherit;
    border-radius: 4px;
  }
  #startScreen .btn:active {
    background: #6b4f2a; color: #000;
    box-shadow: 0 0 40px #6b4f2a;
  }
  #startScreen .warning {
    margin-top: 25px; font-size: 11px;
    color: #5a4a3a; max-width: 320px;
    line-height: 1.5; font-style: italic;
  }

  /* HUD */
  #hud { position: fixed; inset: 0; pointer-events: none; z-index: 100; }

  /* Прицел */
  #crosshair {
    position: fixed; top: 50%; left: 50%;
    width: 6px; height: 6px; border-radius: 50%;
    background: rgba(200, 180, 140, 0.6);
    transform: translate(-50%, -50%);
    box-shadow: 0 0 8px rgba(200, 180, 140, 0.5);
    transition: all 0.2s;
  }
  #crosshair.interact {
    width: 16px; height: 16px;
    background: transparent;
    border: 2px solid #a68b5b;
  }

  /* Здоровье */
  #vitals {
    position: fixed; top: 10px; left: 10px;
    width: calc(50vw - 15px); max-width: 200px;
    z-index: 100;
  }
  .stat-bar { margin-bottom: 6px; }
  .stat-bar .label {
    font-size: 9px; letter-spacing: 1px;
    color: #8b7355; margin-bottom: 2px;
    text-transform: uppercase;
    text-shadow: 0 0 3px #000;
  }
  .stat-bar .track {
    height: 6px; background: rgba(0,0,0,0.6);
    border: 1px solid #3a2f20; border-radius: 3px;
    overflow: hidden;
  }
  .stat-bar .fill { height: 100%; transition: width 0.4s; }
  .fill.health { background: linear-gradient(90deg, #8b2020, #c44040); }
  .fill.infection { background: linear-gradient(90deg, #4a6b2a, #7fa845); }
  .fill.sanity { background: linear-gradient(90deg, #2a3a6b, #4a6ba8); }

  /* Инвентарь - мини-версия */
  #inventory {
    position: fixed; top: 10px; right: 10px;
    width: calc(50vw - 15px); max-width: 180px;
    background: rgba(10, 6, 5, 0.85);
    border: 1px solid #3a2f20; padding: 8px 10px;
    z-index: 100; font-size: 10px;
    border-radius: 4px;
  }
  #inventory h4 {
    color: #a68b5b; font-size: 9px; letter-spacing: 2px;
    margin-bottom: 6px; border-bottom: 1px solid #3a2f20;
    padding-bottom: 4px; font-weight: normal;
  }
  #inventory .item {
    display: flex; justify-content: space-between;
    padding: 2px 0; color: #8b7355;
  }
  #inventory .item .count { color: #a68b5b; }
  #inventory .money {
    border-top: 1px solid #3a2f20;
    margin-top: 4px; padding-top: 4px;
  }

  /* Локация */
  #info {
    position: fixed; top: 10px; left: 50%;
    transform: translateX(-50%);
    z-index: 100; text-align: center;
    pointer-events: none;
  }
  #location {
    font-size: 12px; letter-spacing: 2px;
    color: #a68b5b; text-shadow: 0 0 10px #000;
  }
  #time {
    font-size: 9px; color: #6b5a3f;
    letter-spacing: 1px; font-style: italic;
    margin-top: 2px;
  }

  /* Уведомления */
  #notifications {
    position: fixed; top: 90px; left: 50%;
    transform: translateX(-50%);
    z-index: 200; display: flex;
    flex-direction: column; align-items: center;
    gap: 6px; pointer-events: none;
    width: 90%; max-width: 400px;
  }
  .notif {
    padding: 8px 16px; background: rgba(10, 6, 5, 0.92);
    border-left: 2px solid #a68b5b;
    color: #d4c5a0; font-size: 12px;
    letter-spacing: 0.5px;
    animation: slideDown 0.4s ease;
    border-radius: 2px;
    text-align: center;
  }
  .notif.danger { border-color: #8b2020; color: #c44040; }
  .notif.good { border-color: #7fa845; color: #a8c060; }
  @keyframes slideDown {
    from { opacity: 0; transform: translateY(-10px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* Диалог */
  #dialogue {
    position: fixed; bottom: 0; left: 0; right: 0;
    background: linear-gradient(transparent, rgba(5,3,2,0.98) 30%);
    padding: 20px 20px 30px; z-index: 150;
    display: none;
    padding-bottom: calc(30px + env(safe-area-inset-bottom));
  }
  #dialogue.active { display: block; }
  #dialogue .speaker {
    color: #a68b5b; font-size: 13px;
    letter-spacing: 2px; margin-bottom: 8px;
    text-transform: uppercase;
  }
  #dialogue .text {
    color: #d4c5a0; font-size: 14px;
    line-height: 1.6; font-style: italic;
    margin-bottom: 12px;
  }
  #dialogue .choices {
    display: flex; flex-direction: column;
    gap: 8px;
  }
  #dialogue .choice {
    padding: 12px 16px; border: 1px solid #3a2f20;
    color: #a68b5b; cursor: pointer;
    font-size: 13px; letter-spacing: 0.5px;
    background: rgba(0,0,0,0.6);
    transition: all 0.15s; text-align: center;
    border-radius: 4px;
  }
  #dialogue .choice:active {
    border-color: #a68b5b; color: #d4c5a0;
    background: rgba(107, 79, 42, 0.4);
  }

  /* ===== ТАЧ-УПРАВЛЕНИЕ ===== */
  #touchControls {
    position: fixed; inset: 0;
    z-index: 120; pointer-events: none;
    display: none;
  }
  #touchControls.active { display: block; }

  /* Левый джойстик */
  #joystick {
    position: absolute;
    bottom: calc(30px + env(safe-area-inset-bottom));
    left: 25px;
    width: 120px; height: 120px;
    border-radius: 50%;
    background: rgba(0,0,0,0.4);
    border: 2px solid rgba(166, 139, 91, 0.4);
    pointer-events: auto;
    touch-action: none;
  }
  #joystickKnob {
    position: absolute;
    top: 50%; left: 50%;
    width: 50px; height: 50px;
    border-radius: 50%;
    background: rgba(166, 139, 91, 0.6);
    border: 2px solid rgba(166, 139, 91, 0.9);
    transform: translate(-50%, -50%);
    transition: none;
    box-shadow: 0 0 15px rgba(166, 139, 91, 0.4);
  }

  /* Зона свайпа для камеры */
  #cameraZone {
    position: absolute;
    top: 80px; bottom: 160px;
    left: 140px; right: 0;
    pointer-events: auto;
    touch-action: none;
  }

  /* Кнопки действий */
  #actionButtons {
    position: absolute;
    bottom: calc(30px + env(safe-area-inset-bottom));
    right: 20px;
    display: flex; flex-direction: column;
    gap: 12px; pointer-events: auto;
  }
  .action-btn {
    width: 64px; height: 64px;
    border-radius: 50%;
    background: rgba(10, 6, 5, 0.7);
    border: 2px solid rgba(166, 139, 91, 0.5);
    color: #a68b5b;
    font-size: 20px;
    display: flex;
    align-items: center; justify-content: center;
    touch-action: manipulation;
    user-select: none;
    -webkit-user-select: none;
    transition: all 0.1s;
    font-family: inherit;
    box-shadow: 0 0 15px rgba(0,0,0,0.5);
  }
  .action-btn:active {
    background: rgba(166, 139, 91, 0.6);
    color: #000;
    transform: scale(0.92);
  }
  .action-btn.small {
    width: 52px; height: 52px;
    font-size: 16px;
  }
  .action-btn.run-active {
    background: rgba(166, 139, 91, 0.7);
    color: #000;
    border-color: #d4c5a0;
  }

  /* Кнопка "назад" для выхода из диалога */
  #exitDialogue {
    position: fixed;
    top: calc(10px + env(safe-area-inset-top)); 
    right: 10px;
    padding: 8px 16px;
    background: rgba(139, 32, 32, 0.8);
    color: #d4c5a0;
    border: 1px solid #c44040;
    border-radius: 4px;
    font-size: 12px;
    z-index: 200;
    display: none;
    font-family: inherit;
  }
  #exitDialogue.visible { display: block; }

  /* Экран смерти */
  #deathScreen {
    position: fixed; inset: 0;
    background: radial-gradient(ellipse at center, #1a0505, #000);
    display: none; flex-direction: column;
    align-items: center; justify-content: center;
    z-index: 500; padding: 20px; text-align: center;
  }
  #deathScreen.active { display: flex; }
  #deathScreen h1 {
    font-size: clamp(44px, 15vw, 72px); color: #8b2020;
    letter-spacing: 6px; margin-bottom: 20px;
    text-shadow: 0 0 40px #5a0a0a;
    font-weight: normal;
  }
  #deathScreen p {
    color: #6b5a3f; font-size: 13px;
    margin: 6px 0; font-style: italic;
  }
  #deathScreen .btn {
    margin-top: 30px; padding: 14px 40px;
    border: 1px solid #8b2020; color: #c44040;
    font-size: 14px; letter-spacing: 3px;
    background: transparent; cursor: pointer;
    font-family: inherit;
    border-radius: 4px;
  }

  .hidden { display: none !important; }
  .flash-red { animation: flashRed 0.5s; }
  @keyframes flashRed {
    0%, 100% { background: transparent; }
    50% { background: rgba(139, 32, 32, 0.3); }
  }

  /* Поворот экрана: подсказка */
  #rotateHint {
    position: fixed; inset: 0;
    background: #0a0605;
    display: none;
    flex-direction: column;
    align-items: center; justify-content: center;
    z-index: 4000; color: #a68b5b;
    padding: 30px; text-align: center;
  }
  #rotateHint.show { display: flex; }
  #rotateHint .icon {
    font-size: 60px; margin-bottom: 20px;
    animation: rotate 2s infinite;
  }
  @keyframes rotate {
    0%, 100% { transform: rotate(0deg); }
    50% { transform: rotate(90deg); }
  }
  #rotateHint h3 { font-size: 18px; letter-spacing: 2px; margin-bottom: 10px; }
  #rotateHint p { font-size: 13px; color: #6b5a3f; line-height: 1.6; }
</style>
</head>
<body>

<!-- Подсказка повернуть телефон -->
<div id="rotateHint">
  <div class="icon">📱</div>
  <h3>ПОВЕРНИТЕ ТЕЛЕФОН</h3>
  <p>Игра лучше работает в горизонтальном положении<br>(альбомная ориентация)</p>
</div>

<!-- Загрузка -->
<div id="loading">
  <h2>LA PESTE NOIRE</h2>
  <p>Генерация заражённого города...</p>
  <div class="bar"><div class="fill" id="loadFill"></div></div>
</div>

<!-- Старт -->
<div id="startScreen" class="hidden">
  <h1>LA PESTE NOIRE</h1>
  <h3>ЧЁРНАЯ СМЕРТЬ</h3>
  <p>Франция, 1348 год</p>
  <p>Карл Фридрих Мюллер прибывает из Германии</p>
  <p style="color: #6b5a3f; margin-top: 12px;">Но чума уже здесь...</p>
  <button class="btn" id="startBtn">ВОЙТИ В ГОРОД</button>
  <div class="warning">
    ⚠️ Игра содержит сцены болезни и смерти
  </div>
</div>

<!-- HUD -->
<div id="hud" class="hidden">
  <div id="crosshair"></div>

  <div id="info">
    <div id="location">СТАНЦИЯ</div>
    <div id="time">День 1 · 08:42</div>
  </div>

  <div id="vitals">
    <div class="stat-bar">
      <div class="label">Здоровье</div>
      <div class="track"><div class="fill health" id="healthBar" style="width:100%"></div></div>
    </div>
    <div class="stat-bar">
      <div class="label">Заражение</div>
      <div class="track"><div class="fill infection" id="infectionBar" style="width:0%"></div></div>
    </div>
    <div class="stat-bar">
      <div class="label">Рассудок</div>
      <div class="track"><div class="fill sanity" id="sanityBar" style="width:100%"></div></div>
    </div>
  </div>

  <div id="inventory">
    <h4>ИНВЕНТАРЬ</h4>
    <div id="invItems"></div>
  </div>
</div>

<!-- Тач-управление -->
<div id="touchControls">
  <div id="cameraZone"></div>

  <div id="joystick">
    <div id="joystickKnob"></div>
  </div>

  <div id="actionButtons">
    <button class="action-btn small" id="btnRun" title="Бег">🏃</button>
    <button class="action-btn small" id="btnFlash" title="Фонарь">🔦</button>
    <button class="action-btn" id="btnInteract" title="Действие">E</button>
  </div>
</div>

<button id="exitDialogue">✕ Закрыть</button>

<div id="notifications"></div>

<div id="dialogue">
  <div class="speaker"></div>
  <div class="text"></div>
  <div class="choices"></div>
</div>

<div id="deathScreen">
  <h1>MORS</h1>
  <p>Чума забрала ещё одну жизнь...</p>
  <p>Карл Фридрих Мюллер, 1348</p>
  <button class="btn" onclick="location.reload()">НАЧАТЬ ЗАНОВО</button>
</div>

<script type="importmap">
{
  "imports": {
    "three": "https://unpkg.com/three@0.160.0/build/three.module.js"
  }
}
</script>

<script type="module">
import * as THREE from 'three';

// ============================================================
// ШУМ ПЕРЛИНА
// ============================================================
class Perlin {
  constructor(seed = 1348) {
    this.p = new Uint8Array(512);
    let perm = [];
    for (let i = 0; i < 256; i++) perm[i] = i;
    let s = seed;
    const rnd = () => { s = (s * 9301 + 49297) % 233280; return s / 233280; };
    for (let i = 255; i > 0; i--) {
      const j = Math.floor(rnd() * (i + 1));
      [perm[i], perm[j]] = [perm[j], perm[i]];
    }
    for (let i = 0; i < 512; i++) this.p[i] = perm[i & 255];
  }
  fade(t) { return t * t * t * (t * (t * 6 - 15) + 10); }
  lerp(a, b, t) { return a + t * (b - a); }
  grad(h, x, y) {
    const v = h & 3;
    const g = [[1,1],[-1,1],[1,-1],[-1,-1]][v];
    return g[0] * x + g[1] * y;
  }
  noise(x, y) {
    const X = Math.floor(x) & 255, Y = Math.floor(y) & 255;
    x -= Math.floor(x); y -= Math.floor(y);
    const u = this.fade(x), v = this.fade(y);
    const aa = this.p[this.p[X] + Y], ab = this.p[this.p[X] + Y + 1];
    const ba = this.p[this.p[X + 1] + Y], bb = this.p[this.p[X + 1] + Y + 1];
    return this.lerp(
      this.lerp(this.grad(aa, x, y), this.grad(ba, x - 1, y), u),
      this.lerp(this.grad(ab, x, y - 1), this.grad(bb, x - 1, y - 1), u),
      v
    );
  }
}

// ============================================================
// ЗВУК
// ============================================================
class AudioEngine {
  constructor() { this.ctx = null; this.master = null; this.enabled = false; }
  init() {
    if (this.ctx) return;
    try {
      this.ctx = new (window.AudioContext || window.webkitAudioContext)();
      this.master = this.ctx.createGain();
      this.master.gain.value = 0.25;
      this.master.connect(this.ctx.destination);
      this.enabled = true;
    } catch(e) { console.warn('Audio failed', e); }
  }
  resume() { if (this.ctx && this.ctx.state === 'suspended') this.ctx.resume(); }
  playTone(freq, duration, type = 'sine', vol = 0.2) {
    if (!this.enabled) return;
    try {
      const osc = this.ctx.createOscillator();
      const gain = this.ctx.createGain();
      osc.type = type; osc.frequency.value = freq;
      gain.gain.setValueAtTime(0, this.ctx.currentTime);
      gain.gain.linearRampToValueAtTime(vol, this.ctx.currentTime + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);
      osc.connect(gain); gain.connect(this.master);
      osc.start(); osc.stop(this.ctx.currentTime + duration);
    } catch(e) {}
  }
  playNoise(duration, vol = 0.15) {
    if (!this.enabled) return;
    try {
      const buffer = this.ctx.createBuffer(1, this.ctx.sampleRate * duration, this.ctx.sampleRate);
      const data = buffer.getChannelData(0);
      for (let i = 0; i < data.length; i++) data[i] = Math.random() * 2 - 1;
      const src = this.ctx.createBufferSource();
      src.buffer = buffer;
      const gain = this.ctx.createGain();
      gain.gain.value = vol;
      const filter = this.ctx.createBiquadFilter();
      filter.type = 'lowpass'; filter.frequency.value = 400;
      src.connect(filter); filter.connect(gain); gain.connect(this.master);
      src.start();
    } catch(e) {}
  }
  footstep() { this.playNoise(0.15, 0.08); }
  bell() { this.playTone(220, 2.5, 'sine', 0.3); this.playTone(110, 3, 'sine', 0.2); }
  cough() { this.playNoise(0.4, 0.2); this.playTone(180, 0.3, 'sawtooth', 0.1); }
  whisper() { this.playNoise(1.5, 0.05); }
  pickup() { this.playTone(660, 0.1, 'sine', 0.15); this.playTone(880, 0.15, 'sine', 0.1); }
}

// ============================================================
// СОСТОЯНИЕ
// ============================================================
const Game = {
  health: 100, infection: 0, sanity: 100, money: 40,
  day: 1, hour: 8, minute: 42,
  patientsCured: 0,
  inventory: {
    'Полынь': 2, 'Шалфей': 1, 'Чеснок': 1, 'Мята': 1,
    'Свеча': 2, 'Бинт': 3, 'Травяной отвар': 1, 'Фляга воды': 1
  },
  currentLocation: 'СТАНЦИЯ',
  playing: false, flashlight: false,
  hasMask: false
};

const audio = new AudioEngine();

// ============================================================
// THREE.JS
// ============================================================
let scene, camera, renderer, clock;
let ground, sun, ambient, moon, flashlight;
let interactables = [];
let rats = [];
let npcs = [];
let particles = [];

let velocity = new THREE.Vector3();
let direction = new THREE.Vector3();
let pitch = 0, yaw = 0;
let onGround = true;

const PLAYER_HEIGHT = 1.7;
const PLAYER_SPEED = 4;
const RUN_SPEED = 7;
const WORLD_SIZE = 200;

// Состояние джойстика
const moveInput = { x: 0, y: 0 };
let isRunning = false;

// ============================================================
// ИНИЦИАЛИЗАЦИЯ
// ============================================================
function initScene() {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x1a1410);
  scene.fog = new THREE.FogExp2(0x1a1410, 0.025);

  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 500);
  camera.position.set(0, PLAYER_HEIGHT, 0);

  renderer = new THREE.WebGLRenderer({
    antialias: false,
    powerPreference: 'high-performance'
  });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5));
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 0.8;
  document.body.appendChild(renderer.domElement);

  clock = new THREE.Clock();

  ambient = new THREE.AmbientLight(0x3a2f20, 0.6);
  scene.add(ambient);

  sun = new THREE.DirectionalLight(0xc4a060, 0.5);
  sun.position.set(50, 80, 30);
  sun.castShadow = true;
  sun.shadow.mapSize.width = 1024;
  sun.shadow.mapSize.height = 1024;
  sun.shadow.camera.left = -60;
  sun.shadow.camera.right = 60;
  sun.shadow.camera.top = 60;
  sun.shadow.camera.bottom = -60;
  scene.add(sun);

  moon = new THREE.DirectionalLight(0x4060a0, 0.0);
  moon.position.set(-50, 80, -30);
  scene.add(moon);

  flashlight = new THREE.SpotLight(0xffe0a0, 0, 20, Math.PI / 5, 0.4, 1.5);
  flashlight.position.set(0, 0, 0);
  flashlight.target.position.set(0, 0, -1);
  camera.add(flashlight);
  camera.add(flashlight.target);
  scene.add(camera);

  window.addEventListener('resize', onResize);
  window.addEventListener('orientationchange', () => setTimeout(onResize, 300));
}

function onResize() {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
  checkOrientation();
}

function checkOrientation() {
  const hint = document.getElementById('rotateHint');
  const isLandscape = window.innerWidth > window.innerHeight;
  const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
  
  if (isMobile && !isLandscape && Game.playing) {
    hint.classList.add('show');
  } else {
    hint.classList.remove('show');
  }
}

// ============================================================
// МИР
// ============================================================
const perlin = new Perlin(1348);

function initWorld() {
  const groundGeo = new THREE.PlaneGeometry(WORLD_SIZE, WORLD_SIZE, 32, 32);
  const groundMat = new THREE.MeshStandardMaterial({ color: 0x2a2018, roughness: 0.95 });
  
  const pos = groundGeo.attributes.position;
  for (let i = 0; i < pos.count; i++) {
    const x = pos.getX(i), y = pos.getY(i);
    pos.setZ(i, perlin.noise(x * 0.05, y * 0.05) * 0.8);
  }
  groundGeo.computeVertexNormals();
  
  ground = new THREE.Mesh(groundGeo, groundMat);
  ground.rotation.x = -Math.PI / 2;
  ground.receiveShadow = true;
  scene.add(ground);

  createRoads();
  createBuildings();
  createRats(20);
  createFogParticles();
  createNPCs();
}

function createRoads() {
  const roadMat = new THREE.MeshStandardMaterial({ color: 0x1a1510, roughness: 1 });
  
  const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(8, WORLD_SIZE), roadMat);
  roadNS.rotation.x = -Math.PI / 2;
  roadNS.position.y = 0.01;
  roadNS.receiveShadow = true;
  scene.add(roadNS);
  
  const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(WORLD_SIZE, 8), roadMat);
  roadEW.rotation.x = -Math.PI / 2;
  roadEW.position.y = 0.01;
  roadEW.receiveShadow = true;
  scene.add(roadEW);
}

function createBuildings() {
  const data = [
    { x: -30, z: 20, w: 8, h: 5, d: 8, color: 0x3a3025, type: 'poor' },
    { x: -42, z: 28, w: 7, h: 4, d: 9, color: 0x332a1f, type: 'poor' },
    { x: -25, z: 35, w: 9, h: 5, d: 7, color: 0x3a3025, type: 'poor' },
    { x: 0, z: -35, w: 16, h: 18, d: 20, color: 0x4a3f30, type: 'church' },
    { x: 20, z: -30, w: 7, h: 6, d: 7, color: 0x3f3528, type: 'normal' },
    { x: 30, z: 10, w: 10, h: 6, d: 10, color: 0x453a2c, type: 'market' },
    { x: 15, z: 40, w: 9, h: 5, d: 10, color: 0x3a3520, type: 'herbalist' },
    { x: -10, z: 5, w: 12, h: 7, d: 10, color: 0x3f3020, type: 'tavern' },
    { x: 55, z: -40, w: 12, h: 6, d: 12, color: 0x2a2515, type: 'quarantine' },
    { x: 68, z: -30, w: 10, h: 5, d: 10, color: 0x252010, type: 'quarantine' },
    { x: -20, z: -10, w: 8, h: 6, d: 8, color: 0x3a3025, type: 'normal' },
    { x: 20, z: -12, w: 7, h