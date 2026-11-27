<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Neon Asteroids: Space Defender</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        /* Reset e Estilos Globais */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
            -webkit-user-select: none;
        }

        body, html {
            width: 100%;
            height: 100%;
            background-color: #05050a;
            color: #ffffff;
            font-family: 'Orbitron', sans-serif;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* Container Principal do Jogo */
        #game-wrapper {
            position: relative;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: radial-gradient(circle at center, #0d0e21 0%, #030308 100%);
        }

        /* Canvas Responsivo (touch-action apenas no canvas para não bloquear botões) */
        canvas {
            display: block;
            width: 100%;
            height: 100%;
            touch-action: none;
            position: relative;
            z-index: 1;
        }

        /* HUD Superior (Pontuação, Vidas, Recorde) */
        #hud {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            padding: 15px 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            pointer-events: none;
            z-index: 20;
        }

        body, html {
            width: 100%;
            height: 100%;
            background-color: #05050a;
            color: #ffffff;
            font-family: 'Orbitron', sans-serif;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* Container Principal do Jogo */
        #game-wrapper {
            position: relative;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: radial-gradient(circle at center, #0d0e21 0%, #030308 100%);
        }

        /* Canvas Responsivo */
        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        /* HUD Superior (Pontuação, Vidas, Recorde) */
        #hud {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            padding: 15px 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            pointer-events: none;
            z-index: 10;
        }

        .hud-box {
            display: flex;
            flex-direction: column;
            gap: 4px;
        }

        .hud-label {
            font-size: 0.7rem;
            color: #8892b0;
            letter-spacing: 2px;
        }

        .hud-value {
            font-size: 1.4rem;
            font-weight: 700;
            color: #00f3ff;
            text-shadow: 0 0 10px rgba(0, 243, 255, 0.7);
        }

        #high-score-val {
            color: #ff007f;
            text-shadow: 0 0 10px rgba(255, 0, 127, 0.7);
        }

        #lives-container {
            display: flex;
            gap: 8px;
            align-items: center;
        }

        .life-icon {
            width: 22px;
            height: 22px;
            fill: none;
            stroke: #00ff88;
            stroke-width: 2;
            filter: drop-shadow(0 0 6px #00ff88);
            transition: transform 0.2s, opacity 0.2s;
        }

        .life-icon.lost {
            opacity: 0.2;
            stroke: #555;
            filter: none;
        }

        /* Botão de Som no HUD */
        #sound-btn {
            pointer-events: auto;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(0, 243, 255, 0.4);
            color: #00f3ff;
            padding: 8px 12px;
            border-radius: 8px;
            cursor: pointer;
            font-family: 'Orbitron', sans-serif;
            font-size: 0.8rem;
            transition: all 0.2s;
            box-shadow: 0 0 10px rgba(0, 243, 255, 0.2);
        }

        #sound-btn:hover {
            background: rgba(0, 243, 255, 0.2);
            box-shadow: 0 0 15px rgba(0, 243, 255, 0.5);
        }

        /* Indicadores de Power-Up Ativos */
        #powerup-indicators {
            position: absolute;
            top: 75px;
            left: 25px;
            display: flex;
            flex-direction: column;
            gap: 8px;
            pointer-events: none;
            z-index: 10;
        }

        .pu-badge {
            font-size: 0.75rem;
            padding: 4px 10px;
            border-radius: 4px;
            background: rgba(0, 0, 0, 0.6);
            border-left: 3px solid #fff;
            animation: pulse 1s infinite alternate;
        }

        @keyframes pulse {
            from { opacity: 0.7; }
            to { opacity: 1; }
        }

        /* Telas Sobrepostas (Início e Game Over) */
        .overlay-screen {
            position: absolute;
            inset: 0;
            background: rgba(5, 5, 12, 0.88);
            backdrop-filter: blur(6px);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
            z-index: 50;
            pointer-events: auto;
            transition: opacity 0.3s ease;
        }

        .hidden {
            display: none !important;
            pointer-events: none !important;
        }

        .hidden {
            display: none !important;
        }

        .game-title {
            font-size: clamp(2.2rem, 6vw, 4.5rem);
            font-weight: 900;
            letter-spacing: 4px;
            margin-bottom: 10px;
            background: linear-gradient(90deg, #00f3ff, #ff007f);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 0 20px rgba(0, 243, 255, 0.4));
        }

        .game-subtitle {
            font-size: clamp(0.9rem, 2.5vw, 1.2rem);
            color: #a8b2d1;
            margin-bottom: 30px;
            max-width: 600px;
            line-height: 1.5;
        }

        /* Botões Neon Estilizados */
        .neon-btn {
            position: relative;
            z-index: 60;
            pointer-events: auto;
            touch-action: manipulation;
            background: rgba(0, 243, 255, 0.08);
            color: #00f3ff;
            font-family: 'Orbitron', sans-serif;
            font-size: 1.2rem;
            font-weight: 700;
            padding: 16px 40px;
            border: 2px solid #00f3ff;
            border-radius: 50px;
            cursor: pointer;
            letter-spacing: 2px;
            text-transform: uppercase;
            box-shadow: 0 0 15px rgba(0, 243, 255, 0.4), inset 0 0 15px rgba(0, 243, 255, 0.2);
            transition: all 0.25s ease;
            margin-top: 10px;
        }

        .neon-btn:hover, .neon-btn:active {
            background: #00f3ff;
            color: #05050a;
            box-shadow: 0 0 30px rgba(0, 243, 255, 0.9);
            transform: scale(1.05);
        }

        .neon-btn.pink {
            color: #ff007f;
            border-color: #ff007f;
            box-shadow: 0 0 15px rgba(255, 0, 127, 0.4), inset 0 0 15px rgba(255, 0, 127, 0.2);
        }

        .neon-btn.pink:hover, .neon-btn.pink:active {
            background: #ff007f;
            color: #ffffff;
            box-shadow: 0 0 30px rgba(255, 0, 127, 0.9);
        }

        /* Instruções de Controle */
        .controls-info {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
            margin-bottom: 35px;
            font-size: 0.85rem;
            color: #8892b0;
        }

        .control-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            padding: 12px 18px;
            border-radius: 12px;
        }

        .control-card span {
            color: #00ff88;
            font-weight: bold;
        }

        /* Estatísticas do Game Over */
        .stats-box {
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid rgba(255, 0, 127, 0.3);
            border-radius: 16px;
            padding: 20px 40px;
            margin-bottom: 25px;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .stat-row {
            font-size: 1.1rem;
            display: flex;
            justify-content: space-between;
            gap: 30px;
        }

        .new-record-badge {
            color: #ffe600;
            font-size: 0.9rem;
            font-weight: bold;
            text-shadow: 0 0 10px #ffe600;
            animation: pulse 0.6s infinite alternate;
        }

        /* Dica Mobile na parte inferior */
        #mobile-hint {
            position: absolute;
            bottom: 15px;
            width: 100%;
            text-align: center;
            font-size: 0.75rem;
            color: rgba(255, 255, 255, 0.35);
            pointer-events: none;
            z-index: 5;
        }

        @media (max-width: 600px) {
            #hud { padding: 12px 15px; }
            .hud-value { font-size: 1.1rem; }
            .life-icon { width: 18px; height: 18px; }
        }
    </style>
</head>
<body>

<div id="game-wrapper">
    <!-- Canvas Principal -->
    <canvas id="gameCanvas"></canvas>

    <!-- HUD Superior -->
    <div id="hud">
        <div class="hud-box">
            <span class="hud-label">PONTUAÇÃO</span>
            <span class="hud-value" id="score-val">0</span>
        </div>

        <div class="hud-box" style="align-items: center;">
            <span class="hud-label">INTEGRIDADE</span>
            <div id="lives-container">
                <!-- Ícones de Naves/Vidas via SVG Inline -->
                <svg class="life-icon" viewBox="0 0 24 24"><polygon points="12,2 22,20 12,16 2,20"/></svg>
                <svg class="life-icon" viewBox="0 0 24 24"><polygon points="12,2 22,20 12,16 2,20"/></svg>
                <svg class="life-icon" viewBox="0 0 24 24"><polygon points="12,2 22,20 12,16 2,20"/></svg>
            </div>
        </div>

        <div style="display: flex; align-items: center; gap: 15px;">
            <div class="hud-box" style="align-items: flex-end;">
                <span class="hud-label">RECORDE</span>
                <span class="hud-value" id="high-score-val">0</span>
            </div>
            <button id="sound-btn" title="Alternar Áudio">🔊 SOM</button>
        </div>
    </div>

    <!-- Indicadores de Power-Ups Ativos -->
    <div id="powerup-indicators"></div>

    <!-- Dica para Touch -->
    <div id="mobile-hint">ARRASTE PARA MOVER • TIRO AUTOMÁTICO</div>

    <!-- Tela Inicial -->
    <div id="start-screen" class="overlay-screen">
        <h1 class="game-title">NEON DEFENDER</h1>
        <p class="game-subtitle">Destrua asteroides cósmicos, colete melhorias de energia e proteja o setor espacial contra a chuva de meteoros.</p>
        
        <div class="controls-info">
            <div class="control-card">💻 <span>DESKTOP:</span> Setas / WASD ou Mouse (Clique atira)</div>
            <div class="control-card">📱 <span>CELULAR:</span> Toque e arraste em qualquer lugar</div>
        </div>

        <button id="start-btn" type="button" class="neon-btn">INICIAR MISSÃO</button>
    </div>

    <!-- Tela de Game Over -->
    <div id="gameover-screen" class="overlay-screen hidden">
        <h1 class="game-title" style="background: linear-gradient(90deg, #ff007f, #ff8800); -webkit-background-clip: text;">FIM DE JOGO</h1>
        <p class="game-subtitle">Sua nave foi destruída no campo de asteroides.</p>
        
        <div class="stats-box">
            <div id="new-record-msg" class="new-record-badge hidden">★ NOVO RECORDE ESTABELECIDO! ★</div>
            <div class="stat-row">
                <span style="color: #8892b0;">PONTUAÇÃO FINAL:</span>
                <span id="final-score" style="color: #00f3ff; font-weight: bold;">0</span>
            </div>
            <div class="stat-row">
                <span style="color: #8892b0;">MELHOR RECORDE:</span>
                <span id="final-highscore" style="color: #ff007f; font-weight: bold;">0</span>
            </div>
        <button id="restart-btn" type="button" class="neon-btn pink">JOGAR NOVAMENTE</button>
    </div>
</div>

<script>
/**
 * ============================================================================
 * NEON DEFENDER - SPACE SHOOTER ARCADE
 * Totalmente autocontido: Áudio Web API, Partículas, Física e Controles Híbridos
 * ============================================================================
 */

// --- SISTEMA DE ÁUDIO SINTETIZADO (WEB AUDIO API) ---
class SoundSystem {
    constructor() {
        this.ctx = null;
        this.muted = false;
    }

    init() {
        try {
            if (!this.ctx) {
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                if (AudioContext) {
                    this.ctx = new AudioContext();
                }
            }
            if (this.ctx && this.ctx.state === 'suspended') {
                this.ctx.resume().catch(() => {});
            }
        } catch (e) {
            console.warn('Áudio indisponível ou bloqueado pelo navegador:', e);
        }
    }

    toggleMute() {
        this.muted = !this.muted;
        return this.muted;
    }

    // Som de Laser Futurista
    playLaser(isTriple = false) {
        if (this.muted || !this.ctx) return;
        try {
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = isTriple ? 'sawtooth' : 'square';
            
            const now = this.ctx.currentTime;
            osc.frequency.setValueAtTime(isTriple ? 950 : 800, now);
            osc.frequency.exponentialRampToValueAtTime(140, now + 0.12);

            gain.gain.setValueAtTime(0.08, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);

            osc.connect(gain);
            gain.connect(this.ctx.destination);

            osc.start(now);
            osc.stop(now + 0.12);
        } catch (e) {}
    }

    // Som de Explosão (Ruído Branco Filtrado)
    playExplosion(size = 'medium') {
        if (this.muted || !this.ctx) return;
        try {
            const duration = size === 'large' ? 0.5 : (size === 'small' ? 0.18 : 0.3);
            const bufferSize = this.ctx.sampleRate * duration;
            const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
            const data = buffer.getChannelData(0);

            for (let i = 0; i < bufferSize; i++) {
                data[i] = Math.random() * 2 - 1;
            }

            const noise = this.ctx.createBufferSource();
            noise.buffer = buffer;

            const filter = this.ctx.createBiquadFilter();
            filter.type = 'lowpass';
            filter.frequency.setValueAtTime(size === 'large' ? 400 : 800, this.ctx.currentTime);
            filter.frequency.linearRampToValueAtTime(60, this.ctx.currentTime + duration);

            const gain = this.ctx.createGain();
            gain.gain.setValueAtTime(size === 'large' ? 0.25 : 0.15, this.ctx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);

            noise.connect(filter);
            filter.connect(gain);
            gain.connect(this.ctx.destination);

            noise.start();
        } catch (e) {}
    }

    // Som de Power-Up Coletado
    playPowerUp() {
        if (this.muted || !this.ctx) return;
        try {
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'sine';

            const now = this.ctx.currentTime;
            osc.frequency.setValueAtTime(440, now);
            osc.frequency.setValueAtTime(554, now + 0.07);
            osc.frequency.setValueAtTime(659, now + 0.14);
            osc.frequency.setValueAtTime(880, now + 0.21);

            gain.gain.setValueAtTime(0.12, now);
            gain.gain.linearRampToValueAtTime(0.001, now + 0.35);

            osc.connect(gain);
            gain.connect(this.ctx.destination);

            osc.start(now);
            osc.stop(now + 0.35);
        } catch (e) {}
    }

    // Som de Dano na Nave
    playHit() {
        if (this.muted || !this.ctx) return;
        try {
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'sawtooth';

            const now = this.ctx.currentTime;
            osc.frequency.setValueAtTime(160, now);
            osc.frequency.linearRampToValueAtTime(45, now + 0.3);

            gain.gain.setValueAtTime(0.2, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);

            osc.connect(gain);
            gain.connect(this.ctx.destination);

            osc.start(now);
            osc.stop(now + 0.3);
        } catch (e) {}
    }
}

// --- CONFIGURAÇÃO E VARIÁVEIS DO JOGO ---
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const sound = new SoundSystem();

// Elementos da UI
const scoreEl = document.getElementById('score-val');
const highScoreEl = document.getElementById('high-score-val');
const livesContainer = document.getElementById('lives-container');
const puIndicators = document.getElementById('powerup-indicators');
const startScreen = document.getElementById('start-screen');
const gameoverScreen = document.getElementById('gameover-screen');
const soundBtn = document.getElementById('sound-btn');

// Estado Global
let gameState = 'START'; // 'START', 'PLAYING', 'GAMEOVER'
let width = window.innerWidth;
let height = window.innerHeight;
let score = 0;
let highScore = parseInt(localStorage.getItem('neon_defender_highscore')) || 0;
let wave = 1;
let screenShake = 0;
let lastTime = 0;
let player = null;

highScoreEl.textContent = highScore;

// Ajuste Responsivo do Canvas
function resizeCanvas() {
    width = window.innerWidth;
    height = window.innerHeight;
    canvas.width = width;
    canvas.height = height;
    if (player && gameState === 'PLAYING') {
        player.x = Math.min(Math.max(player.x, player.radius), width - player.radius);
        player.y = Math.min(Math.max(player.y, player.radius), height - player.radius);
    }
}
window.addEventListener('resize', resizeCanvas);
resizeCanvas();

// --- CONTROLES (TECLADO, MOUSE E TOQUE) ---
const keys = {};
const pointer = { active: false, x: width / 2, y: height * 0.8 };

window.addEventListener('keydown', (e) => {
    keys[e.code] = true;
    if (e.code === 'Space') {
        e.preventDefault();
        if (gameState !== 'PLAYING') {
            startGame();
        }
    } else if (e.code === 'Enter' && gameState !== 'PLAYING') {
        e.preventDefault();
        startGame();
    }
});

window.addEventListener('keyup', (e) => {
    keys[e.code] = false;
});

// Suporte a Touch (Celular/Tablet)
canvas.addEventListener('touchstart', (e) => {
    if (gameState !== 'PLAYING') return;
    e.preventDefault();
    const touch = e.touches[0];
    pointer.active = true;
    pointer.x = touch.clientX;
    pointer.y = touch.clientY - 40; // Pequeno offset para o dedo não cobrir a nave
}, { passive: false });

canvas.addEventListener('touchmove', (e) => {
    if (gameState !== 'PLAYING') return;
    e.preventDefault();
    const touch = e.touches[0];
    pointer.x = touch.clientX;
    pointer.y = touch.clientY - 40;
}, { passive: false });

canvas.addEventListener('touchend', () => {
    pointer.active = false;
});

// Suporte a Mouse (Opcional no Desktop)
let mouseDown = false;
canvas.addEventListener('mousedown', (e) => {
    if (gameState !== 'PLAYING') return;
    mouseDown = true;
    pointer.active = true;
    pointer.x = e.clientX;
    pointer.y = e.clientY;
});
canvas.addEventListener('mousemove', (e) => {
    if (gameState === 'PLAYING' && mouseDown) {
        pointer.x = e.clientX;
        pointer.y = e.clientY;
    }
});
window.addEventListener('mouseup', () => {
    mouseDown = false;
    pointer.active = false;
});

// --- ENTIDADES DO JOGO ---

// 1. Estrelas de Fundo (Parallax)
class Star {
    constructor() {
        this.reset(true);
    }
    reset(initial = false) {
        this.x = Math.random() * width;
        this.y = initial ? Math.random() * height : -5;
        this.size = Math.random() * 2 + 0.5;
        this.speed = this.size * 45;
        this.alpha = Math.random() * 0.7 + 0.2;
    }
    update(dt) {
        this.y += this.speed * dt;
        if (this.y > height) this.reset();
    }
    draw() {
        ctx.fillStyle = `rgba(200, 230, 255, ${this.alpha})`;
        ctx.fillRect(this.x, this.y, this.size, this.size);
    }
}

// 2. Nave do Jogador
class Player {
    constructor() {
        this.x = width / 2;
        this.y = height * 0.82;
        this.radius = 20;
        this.speed = 460;
        this.lives = 3;
        this.maxLives = 3;
        this.invulnerableTimer = 0;
        this.shootTimer = 0;
        this.baseShootInterval = 0.22;
        
        // Power-ups ativos (tempo restante em segundos)
        this.powerups = {
            triple: 0,
            rapid: 0,
            shield: false
        };
    }

    update(dt) {
        // Reduz timers
        if (this.invulnerableTimer > 0) this.invulnerableTimer -= dt;
        if (this.powerups.triple > 0) this.powerups.triple -= dt;
        if (this.powerups.rapid > 0) this.powerups.rapid -= dt;

        // Movimento via Teclado
        let dx = 0;
        let dy = 0;
        if (keys['ArrowLeft'] || keys['KeyA']) dx -= 1;
        if (keys['ArrowRight'] || keys['KeyD']) dx += 1;
        if (keys['ArrowUp'] || keys['KeyW']) dy -= 1;
        if (keys['ArrowDown'] || keys['KeyS']) dy += 1;

        if (dx !== 0 || dy !== 0) {
            const len = Math.hypot(dx, dy);
            this.x += (dx / len) * this.speed * dt;
            this.y += (dy / len) * this.speed * dt;
            pointer.active = false; // Prioriza teclado se pressionado
        } else if (pointer.active) {
            // Movimento suave seguindo o toque/mouse
            const lerp = 1 - Math.pow(0.0005, dt);
            this.x += (pointer.x - this.x) * lerp;
            this.y += (pointer.y - this.y) * lerp;
        }

        // Limites da tela
        this.x = Math.max(this.radius + 5, Math.min(width - this.radius - 5, this.x));
        this.y = Math.max(this.radius + 5, Math.min(height - this.radius - 5, this.y));

        // Disparo Automático (ou Espaço/Toque)
        this.shootTimer -= dt;
        const interval = this.powerups.rapid > 0 ? this.baseShootInterval * 0.5 : this.baseShootInterval;
        
        if (this.shootTimer <= 0) {
            this.shoot();
            this.shootTimer = interval;
        }

        // Partículas do propulsor
        if (Math.random() < 0.7) {
            particles.push(new Particle(
                this.x + (Math.random() - 0.5) * 8,
                this.y + 18,
                (Math.random() - 0.5) * 30,
                120 + Math.random() * 80,
                '#00f3ff',
                2.5,
                0.25
            ));
        }
    }

    shoot() {
        const isTriple = this.powerups.triple > 0;
        sound.playLaser(isTriple);

        bullets.push(new Bullet(this.x, this.y - 22, 0, -750));

        if (isTriple) {
            bullets.push(new Bullet(this.x - 10, this.y - 15, -140, -730));
            bullets.push(new Bullet(this.x + 10, this.y - 15, 140, -730));
        }
    }

    draw() {
        // Piscar quando invulnerável
        if (this.invulnerableTimer > 0 && Math.floor(this.invulnerableTimer * 15) % 2 === 0) {
            return;
        }

        ctx.save();
        ctx.translate(this.x, this.y);

        // Escudo de Energia (se ativo)
        if (this.powerups.shield) {
            ctx.beginPath();
            ctx.arc(0, 0, this.radius + 10, 0, Math.PI * 2);
            ctx.strokeStyle = '#00ff88';
            ctx.lineWidth = 2.5;
            ctx.shadowColor = '#00ff88';
            ctx.shadowBlur = 15;
            ctx.stroke();
        }

        // Desenho da Nave Neon
        ctx.beginPath();
        ctx.moveTo(0, -22);
        ctx.lineTo(18, 16);
        ctx.lineTo(6, 10);
        ctx.lineTo(0, 15);
        ctx.lineTo(-6, 10);
        ctx.lineTo(-18, 16);
        ctx.closePath();

        ctx.fillStyle = '#071318';
        ctx.fill();
        ctx.lineWidth = 2.5;
        ctx.strokeStyle = '#00f3ff';
        ctx.shadowColor = '#00f3ff';
        ctx.shadowBlur = 15;
        ctx.stroke();

        // Cockpit interno
        ctx.beginPath();
        ctx.moveTo(0, -8);
        ctx.lineTo(5, 4);
        ctx.lineTo(-5, 4);
        ctx.closePath();
        ctx.fillStyle = '#ff007f';
        ctx.shadowColor = '#ff007f';
        ctx.fill();

        ctx.restore();
    }
}

// 3. Projéteis Laser
class Bullet {
    constructor(x, y, vx, vy) {
        this.x = x;
        this.y = y;
        this.vx = vx;
        this.vy = vy;
        this.radius = 4;
        this.markedForDeletion = false;
    }

    update(dt) {
        this.x += this.vx * dt;
        this.y += this.vy * dt;
        if (this.y < -20 || this.x < -20 || this.x > width + 20) {
            this.markedForDeletion = true;
        }
    }

    draw() {
        ctx.save();
        ctx.beginPath();
        ctx.moveTo(this.x, this.y);
        ctx.lineTo(this.x - this.vx * 0.025, this.y - this.vy * 0.025);
        ctx.strokeStyle = '#00f3ff';
        ctx.lineWidth = 4;
        ctx.lineCap = 'round';
        ctx.shadowColor = '#00f3ff';
        ctx.shadowBlur = 12;
        ctx.stroke();
        ctx.restore();
    }
}

// 4. Asteroides Neon Poligonais
class Asteroid {
    constructor(x, y, tier = 3) {
        // tier: 3 = Grande, 2 = Médio, 1 = Pequeno
        this.tier = tier;
        this.radius = tier === 3 ? 42 : (tier === 2 ? 25 : 14);
        this.x = x !== undefined ? x : Math.random() * (width - this.radius * 2) + this.radius;
        this.y = y !== undefined ? y : -this.radius - 10;
        
        const speedMult = 1 + (wave - 1) * 0.12;
        const baseSpeed = (tier === 3 ? 95 : (tier === 2 ? 145 : 210)) * speedMult;
        
        this.vx = (Math.random() - 0.5) * (120 * speedMult);
        this.vy = baseSpeed + Math.random() * 50;
        this.rotation = Math.random() * Math.PI * 2;
        this.rotSpeed = (Math.random() - 0.5) * 3;
        this.hp = tier === 3 ? 3 : (tier === 2 ? 2 : 1);
        this.markedForDeletion = false;
        this.hitFlash = 0;

        // Cores neon variadas por tier
        const palette = ['#ff007f', '#bf00ff', '#ff6600'];
        this.color = palette[tier - 1] || '#ff007f';

        // Gera vértices irregulares para visual estilo Asteroids
        this.vertices = [];
        const numVertices = tier === 3 ? 11 : (tier === 2 ? 9 : 7);
        for (let i = 0; i < numVertices; i++) {
            const angle = (i / numVertices) * Math.PI * 2;
            const dist = this.radius * (0.78 + Math.random() * 0.32);
            this.vertices.push({
                x: Math.cos(angle) * dist,
                y: Math.sin(angle) * dist
            });
        }
    }

    update(dt) {
        this.x += this.vx * dt;
        this.y += this.vy * dt;
        this.rotation += this.rotSpeed * dt;
        if (this.hitFlash > 0) this.hitFlash -= dt;

        // Rebater nas bordas laterais
        if (this.x < this.radius) {
            this.x = this.radius;
            this.vx *= -1;
        } else if (this.x > width - this.radius) {
            this.x = width - this.radius;
            this.vx *= -1;
        }

        // Remove se sair por baixo
        if (this.y > height + this.radius + 30) {
            this.markedForDeletion = true;
        }
    }

    draw() {
        ctx.save();
        ctx.translate(this.x, this.y);
        ctx.rotate(this.rotation);

        ctx.beginPath();
        this.vertices.forEach((v, idx) => {
            if (idx === 0) ctx.moveTo(v.x, v.y);
            else ctx.lineTo(v.x, v.y);
        });
        ctx.closePath();

        ctx.fillStyle = this.hitFlash > 0 ? 'rgba(255, 255, 255, 0.5)' : 'rgba(15, 10, 25, 0.85)';
        ctx.fill();
        
        ctx.lineWidth = 2.5;
        ctx.strokeStyle = this.hitFlash > 0 ? '#ffffff' : this.color;
        ctx.shadowColor = this.color;
        ctx.shadowBlur = 12;
        ctx.stroke();

        ctx.restore();
    }
}

// 5. Power-Ups Coletáveis
class PowerUp {
    constructor(x, y) {
        this.x = x;
        this.y = y;
        this.radius = 16;
        this.vy = 110;
        this.markedForDeletion = false;
        this.angle = 0;

        // Tipos: 'triple' (Tiro Triplo), 'rapid' (Tiro Rápido), 'shield' (Escudo), 'life' (Vida Extra)
        const types = [
            { id: 'triple', color: '#00f3ff', label: '3X' },
            { id: 'rapid',  color: '#ffe600', label: '⚡' },
            { id: 'shield', color: '#00ff88', label: '🛡️' },
            { id: 'life',   color: '#ff007f', label: '+1' }
        ];
        this.type = types[Math.floor(Math.random() * types.length)];
    }

    update(dt) {
        this.y += this.vy * dt;
        this.angle += 3 * dt;
        if (this.y > height + 30) this.markedForDeletion = true;
    }

    draw() {
        ctx.save();
        ctx.translate(this.x, this.y);

        // Anel pulsante externo
        ctx.beginPath();
        ctx.arc(0, 0, this.radius + Math.sin(this.angle * 2) * 3, 0, Math.PI * 2);
        ctx.strokeStyle = this.type.color;
        ctx.lineWidth = 2;
        ctx.shadowColor = this.type.color;
        ctx.shadowBlur = 15;
        ctx.stroke();

        // Fundo interno
        ctx.fillStyle = 'rgba(0, 0, 0, 0.7)';
        ctx.fill();

        // Ícone/Texto
        ctx.fillStyle = this.type.color;
        ctx.font = 'bold 12px Orbitron, sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(this.type.label, 0, 1);

        ctx.restore();
    }
}

// 6. Partículas de Explosão e Efeitos Visuais
class Particle {
    constructor(x, y, vx, vy, color, size, life) {
        this.x = x;
        this.y = y;
        this.vx = vx;
        this.vy = vy;
        this.color = color;
        this.size = size;
        this.life = life;
        this.maxLife = life;
    }

    update(dt) {
        this.x += this.vx * dt;
        this.y += this.vy * dt;
        this.life -= dt;
    }

    draw() {
        const alpha = Math.max(0, this.life / this.maxLife);
        ctx.save();
        ctx.globalAlpha = alpha;
        ctx.fillStyle = this.color;
        ctx.shadowColor = this.color;
        ctx.shadowBlur = 8;
        ctx.beginPath();
        ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
    }
}

// --- GERENCIAMENTO DO JOGO ---
let stars = Array.from({ length: 70 }, () => new Star());
let bullets = [];
let asteroids = [];
let powerups = [];
let particles = [];
let spawnTimer = 0;

function createExplosion(x, y, color, count = 20) {
    for (let i = 0; i < count; i++) {
        const angle = Math.random() * Math.PI * 2;
        const speed = 50 + Math.random() * 240;
        particles.push(new Particle(
            x, y,
            Math.cos(angle) * speed,
            Math.sin(angle) * speed,
            color,
            Math.random() * 3.5 + 1.5,
            0.3 + Math.random() * 0.4
        ));
    }
}

function updateHUD() {
    scoreEl.textContent = score;
    if (score > highScore) {
        highScore = score;
        highScoreEl.textContent = highScore;
        localStorage.setItem('neon_defender_highscore', highScore);
    }

    // Atualiza ícones de vidas
    const icons = livesContainer.querySelectorAll('.life-icon');
    icons.forEach((icon, index) => {
        if (player && index < player.lives) {
            icon.classList.remove('lost');
        } else {
            icon.classList.add('lost');
        }
    });

    // Atualiza badges de Power-Ups ativos
    if (player) {
        let html = '';
        if (player.powerups.triple > 0) {
            html += `<div class="pu-badge" style="color:#00f3ff; border-color:#00f3ff;">TIRO TRIPLO: ${player.powerups.triple.toFixed(1)}s</div>`;
        }
        if (player.powerups.rapid > 0) {
            html += `<div class="pu-badge" style="color:#ffe600; border-color:#ffe600;">TIRO RÁPIDO: ${player.powerups.rapid.toFixed(1)}s</div>`;
        }
        if (player.powerups.shield) {
            html += `<div class="pu-badge" style="color:#00ff88; border-color:#00ff88;">ESCUDO ATIVO</div>`;
        }
        puIndicators.innerHTML = html;
    }
}

function startGame() {
    try {
        sound.init();
    } catch (e) {}

    score = 0;
    wave = 1;
    bullets = [];
    asteroids = [];
    powerups = [];
    particles = [];
    spawnTimer = 0.5;
    player = new Player();
    
    startScreen.classList.add('hidden');
    gameoverScreen.classList.add('hidden');
    gameState = 'PLAYING';
    updateHUD();
}

function triggerGameOver() {
    gameState = 'GAMEOVER';
    sound.playExplosion('large');
    createExplosion(player.x, player.y, '#00f3ff', 45);
    createExplosion(player.x, player.y, '#ff007f', 35);

    const prevHigh = parseInt(localStorage.getItem('neon_defender_highscore')) || 0;
    const isNewRecord = score >= prevHigh && score > 0;

    document.getElementById('final-score').textContent = score;
    document.getElementById('final-highscore').textContent = highScore;
    
    const recordMsg = document.getElementById('new-record-msg');
    if (isNewRecord) recordMsg.classList.remove('hidden');
    else recordMsg.classList.add('hidden');

    setTimeout(() => {
        gameoverScreen.classList.remove('hidden');
    }, 600);
}

function handlePlayerDamage() {
    if (player.invulnerableTimer > 0) return;

    if (player.powerups.shield) {
        player.powerups.shield = false;
        player.invulnerableTimer = 1.2;
        sound.playHit();
        screenShake = 8;
        createExplosion(player.x, player.y, '#00ff88', 25);
        updateHUD();
        return;
    }

    player.lives--;
    player.invulnerableTimer = 2.0;
    screenShake = 15;
    sound.playHit();
    createExplosion(player.x, player.y, '#ff007f', 30);
    updateHUD();

    if (player.lives <= 0) {
        triggerGameOver();
    }
}

// --- LOOP PRINCIPAL DE ATUALIZAÇÃO E RENDERIZAÇÃO ---
function update(dt) {
    // Atualiza estrelas sempre
    stars.forEach(star => star.update(dt));

    if (screenShake > 0) {
        screenShake = Math.max(0, screenShake - dt * 40);
    }

    // Atualiza partículas
    particles.forEach(p => p.update(dt));
    particles = particles.filter(p => p.life > 0);

    if (gameState !== 'PLAYING') return;

    // Progressão de dificuldade (Waves)
    wave = Math.floor(score / 800) + 1;

    // Spawn de Asteroides
    spawnTimer -= dt;
    if (spawnTimer <= 0) {
        const tier = Math.random() < 0.45 ? 3 : (Math.random() < 0.7 ? 2 : 1);
        asteroids.push(new Asteroid(undefined, undefined, tier));
        // Intervalo diminui conforme a onda sobe
        spawnTimer = Math.max(0.35, 1.35 - (wave - 1) * 0.1);
    }

    player.update(dt);
    bullets.forEach(b => b.update(dt));
    asteroids.forEach(a => a.update(dt));
    powerups.forEach(pu => pu.update(dt));

    // Colisão: Tiros vs Asteroides
    bullets.forEach(bullet => {
        if (bullet.markedForDeletion) return;
        asteroids.forEach(asteroid => {
            if (asteroid.markedForDeletion) return;
            const dist = Math.hypot(bullet.x - asteroid.x, bullet.y - asteroid.y);
            if (dist < bullet.radius + asteroid.radius) {
                bullet.markedForDeletion = true;
                asteroid.hp--;
                asteroid.hitFlash = 0.08;
                createExplosion(bullet.x, bullet.y, '#00f3ff', 5);

                if (asteroid.hp <= 0) {
                    asteroid.markedForDeletion = true;
                    const points = asteroid.tier === 3 ? 100 : (asteroid.tier === 2 ? 50 : 25);
                    score += points;
                    
                    sound.playExplosion(asteroid.tier === 3 ? 'large' : (asteroid.tier === 2 ? 'medium' : 'small'));
                    createExplosion(asteroid.x, asteroid.y, asteroid.color, asteroid.tier * 10);
                    screenShake = Math.max(screenShake, asteroid.tier * 2.5);

                    // Fragmentação do asteroide (estilo clássico)
                    if (asteroid.tier > 1) {
                        asteroids.push(new Asteroid(asteroid.x - 10, asteroid.y, asteroid.tier - 1));
                        asteroids.push(new Asteroid(asteroid.x + 10, asteroid.y, asteroid.tier - 1));
                    }

                    // Chance de dropar Power-Up (16%)
                    if (Math.random() < 0.16) {
                        powerups.push(new PowerUp(asteroid.x, asteroid.y));
                    }
                }
            }
        });
    });

    // Colisão: Nave vs Asteroides
    asteroids.forEach(asteroid => {
        if (asteroid.markedForDeletion) return;
        const dist = Math.hypot(player.x - asteroid.x, player.y - asteroid.y);
        if (dist < player.radius + asteroid.radius - 5) {
            asteroid.markedForDeletion = true;
            createExplosion(asteroid.x, asteroid.y, asteroid.color, 18);
            handlePlayerDamage();
        }
    });

    // Colisão: Nave vs Power-Ups
    powerups.forEach(pu => {
        if (pu.markedForDeletion) return;
        const dist = Math.hypot(player.x - pu.x, player.y - pu.y);
        if (dist < player.radius + pu.radius + 5) {
            pu.markedForDeletion = true;
            sound.playPowerUp();
            score += 50;
            createExplosion(pu.x, pu.y, pu.type.color, 15);

            if (pu.type.id === 'triple') player.powerups.triple = 10;
            if (pu.type.id === 'rapid') player.powerups.rapid = 10;
            if (pu.type.id === 'shield') player.powerups.shield = true;
            if (pu.type.id === 'life') {
                if (player.lives < player.maxLives) player.lives++;
                else score += 150; // Bônus se já estiver com vida cheia
            }
        }
    });

    // Limpeza de entidades removidas
    bullets = bullets.filter(b => !b.markedForDeletion);
    asteroids = asteroids.filter(a => !a.markedForDeletion);
    powerups = powerups.filter(pu => !pu.markedForDeletion);

    updateHUD();
}

function draw() {
    ctx.clearRect(0, 0, width, height);

    ctx.save();
    // Efeito de tremor na tela (Screen Shake)
    if (screenShake > 0) {
        const dx = (Math.random() - 0.5) * screenShake;
        const dy = (Math.random() - 0.5) * screenShake;
        ctx.translate(dx, dy);
    }

    // Desenha fundo estrelado
    stars.forEach(star => star.draw());

    // Desenha elementos ativos
    powerups.forEach(pu => pu.draw());
    bullets.forEach(b => b.draw());
    asteroids.forEach(a => a.draw());
    particles.forEach(p => p.draw());

    if (gameState === 'PLAYING' && player) {
        player.draw();
    }

    ctx.restore();
}

function gameLoop(timestamp) {
    const dt = Math.min((timestamp - lastTime) / 1000, 0.1); // Limita dt para evitar saltos ao trocar de aba
    lastTime = timestamp;

    update(dt);
    draw();

    requestAnimationFrame(gameLoop);
}

// --- EVENTOS DE INTERFACE ---
const startBtn = document.getElementById('start-btn');
const restartBtn = document.getElementById('restart-btn');

function bindStartTrigger(btn) {
    if (!btn) return;
    btn.addEventListener('click', (e) => {
        e.preventDefault();
        e.stopPropagation();
        startGame();
    });
    btn.addEventListener('touchend', (e) => {
        e.preventDefault();
        e.stopPropagation();
        startGame();
    }, { passive: false });
}

bindStartTrigger(startBtn);
bindStartTrigger(restartBtn);

soundBtn.addEventListener('click', (e) => {
    e.stopPropagation();
    sound.init();
    const isMuted = sound.toggleMute();
    soundBtn.textContent = isMuted ? '🔇 MUDO' : '🔊 SOM';
    soundBtn.style.borderColor = isMuted ? '#ff007f' : 'rgba(0, 243, 255, 0.4)';
    soundBtn.style.color = isMuted ? '#ff007f' : '#00f3ff';
});

// Inicia o loop visual ao carregar a página
if (document.readyState === 'complete') {
    lastTime = performance.now();
    requestAnimationFrame(gameLoop);
} else {
    window.addEventListener('load', () => {
        lastTime = performance.now();
        requestAnimationFrame(gameLoop);
    });
}
</script>
</body>
</html>
