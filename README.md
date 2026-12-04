index.html<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Супергерой: Защитник Земли</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
            -webkit-user-select: none;
        }
        html, body {
            width: 100%;
            height: 100%;
            background-color: #050714;
            overflow: hidden;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            touch-action: none;
        }
        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
        /* Верхняя панель интерфейса */
        #hud {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: #ffffff;
            pointer-events: none;
            z-index: 5;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.8);
        }
        .hud-box {
            background: rgba(15, 23, 42, 0.7);
            border: 1px solid rgba(56, 189, 248, 0.4);
            padding: 8px 14px;
            border-radius: 12px;
            font-size: 16px;
            font-weight: bold;
        }
        #hearts {
            color: #ff4757;
            font-size: 20px;
            letter-spacing: 3px;
        }
        #powerBarContainer {
            position: fixed;
            top: 62px;
            left: 50%;
            transform: translateX(-50%);
            width: 200px;
            height: 8px;
            background: rgba(255, 255, 255, 0.15);
            border-radius: 10px;
            overflow: hidden;
            display: none;
            z-index: 5;
        }
        #powerBar {
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, #facc15, #ef4444);
        }
        /* Стартовый и финальный экраны */
        .overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at center, rgba(15, 23, 42, 0.85) 0%, rgba(5, 7, 20, 0.96) 100%);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            z-index: 20;
            padding: 20px;
        }
        .overlay h1 {
            font-size: 36px;
            color: #38bdf8;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 10px;
            text-shadow: 0 0 20px rgba(56, 189, 248, 0.7);
        }
        .overlay h2 {
            font-size: 32px;
            color: #ff4757;
            margin-bottom: 15px;
            text-shadow: 0 0 15px rgba(255, 71, 87, 0.6);
        }
        .overlay p {
            font-size: 16px;
            color: #cbd5e1;
            max-width: 320px;
            line-height: 1.5;
            margin-bottom: 25px;
        }
        .stats-card {
            background: rgba(30, 41, 59, 0.8);
            border: 2px solid #38bdf8;
            border-radius: 16px;
            padding: 18px 30px;
            margin-bottom: 25px;
            min-width: 240px;
        }
        .stats-card div {
            font-size: 18px;
            margin: 8px 0;
        }
        .highlight {
            color: #facc15;
            font-weight: bold;
            font-size: 22px;
        }
        .btn-play {
            background: linear-gradient(135deg, #ef4444, #dc2626);
            color: white;
            border: 2px solid #fca5a5;
            padding: 16px 40px;
            font-size: 20px;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 0 25px rgba(239, 68, 68, 0.6);
            transition: transform 0.1s;
        }
        .btn-play:active {
            transform: scale(0.95);
        }
        .hidden {
            display: none !important;
        }
    </style>
</head>
<body>

    <!-- Игровой интерфейс -->
    <div id="hud">
        <div class="hud-box">Очки: <span id="scoreDisplay">0</span></div>
        <div class="hud-box">Волна: <span id="waveDisplay">1</span></div>
        <div class="hud-box" id="hearts">❤️❤️❤️</div>
    </div>

    <!-- Индикатор супер-лазера -->
    <div id="powerBarContainer">
        <div id="powerBar"></div>
    </div>

    <!-- Экран старта -->
    <div id="startScreen" class="overlay">
        <h1>Супер-Полёт</h1>
        <p>Води пальцем по экрану, чтобы летать. Твои тепловые лазеры уничтожают кометы автоматически. Собирай жёлтые кристаллы для тройного луча и зелёные сферы для защиты!</p>
        <button class="btn-play" id="startBtn">ВЗЛЕТЕТЬ 🚀</button>
    </div>

    <!-- Экран поражения -->
    <div id="gameOverScreen" class="overlay hidden">
        <h2>Земля под угрозой!</h2>
        <div class="stats-card">
            <div>Счёт: <span id="finalScore" class="highlight">0</span></div>
            <div>Рекорд: <span id="bestScore" class="highlight">0</span></div>
            <div>Уничтожено комет: <span id="cometsDestroyed" class="highlight">0</span></div>
        </div>
        <button class="btn-play" id="restartBtn">ИГРАТЬ СНОВА 🔄</button>
    </div>

    <canvas id="gameCanvas"></canvas>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        // Элементы интерфейса
        const scoreDisplay = document.getElementById('scoreDisplay');
        const waveDisplay = document.getElementById('waveDisplay');
        const heartsDisplay = document.getElementById('hearts');
        const powerBarContainer = document.getElementById('powerBarContainer');
        const powerBar = document.getElementById('powerBar');
        const startScreen = document.getElementById('startScreen');
        const gameOverScreen = document.getElementById('gameOverScreen');
        const finalScoreEl = document.getElementById('finalScore');
        const bestScoreEl = document.getElementById('bestScore');
        const cometsDestroyedEl = document.getElementById('cometsDestroyed');
        const startBtn = document.getElementById('startBtn');
        const restartBtn = document.getElementById('restartBtn');

        // Настройка размеров холста
        let width, height;
        function resizeCanvas() {
            width = canvas.width = window.innerWidth;
            height = canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        // Игровые переменные
        let gameState = 'START'; // START, PLAYING, GAMEOVER
        let score = 0;
        let bestScore = localStorage.getItem('superhero_best') || 0;
        let cometsKilled = 0;
        let wave = 1;
        let frameCount = 0;
        let screenShake = 0;

        // Массивы игровых объектов
        let stars = [];
        let lasers = [];
        let comets = [];
        let particles = [];
        let powerups = [];
        let floatingTexts = [];

        // Объект Супергероя
        const hero = {
            x: width / 2,
            y: height * 0.75,
            targetX: width / 2,
            targetY: height * 0.75,
            radius: 22,
            hp: 3,
            maxHp: 3,
            invulnerable: 0,
            hasShield: false,
            tripleLaserTimer: 0,
            maxTripleTimer: 450, // ~7.5 секунд при 60 FPS
            fireRate: 11,
            capeWave: 0,
            tilt: 0
        };

        // Инициализация звёздного неба (3 слоя параллакса)
        function initStars() {
            stars = [];
            for (let i = 0; i < 90; i++) {
                stars.push({
                    x: Math.random() * width,
                    y: Math.random() * height,
                    size: Math.random() * 2.2 + 0.5,
                    speed: Math.random() * 2.5 + 0.8,
                    alpha: Math.random() * 0.8 + 0.2
                });
            }
        }
        initStars();

        // Управление касанием и мышью
        let isTouching = false;
        let touchOffsetX = 0;
        let touchOffsetY = 0;

        function handleStart(x, y) {
            if (gameState !== 'PLAYING') return;
            isTouching = true;
            touchOffsetX = hero.x - x;
            touchOffsetY = hero.y - y;
        }

        function handleMove(x, y) {
            if (!isTouching || gameState !== 'PLAYING') return;
            hero.targetX = x + touchOffsetX;
            hero.targetY = y + touchOffsetY;

            // Ограничение полёта границами экрана
            const pad = 28;
            if (hero.targetX < pad) hero.targetX = pad;
            if (hero.targetX > width - pad) hero.targetX = width - pad;
            if (hero.targetY < pad + 40) hero.targetY = pad + 40;
            if (hero.targetY > height - pad) hero.targetY = height - pad;
        }

        function handleEnd() {
            isTouching = false;
        }

        canvas.addEventListener('touchstart', (e) => {
            e.preventDefault();
            handleStart(e.touches[0].clientX, e.touches[0].clientY);
        }, { passive: false });

        canvas.addEventListener('touchmove', (e) => {
            e.preventDefault();
            handleMove(e.touches[0].clientX, e.touches[0].clientY);
        }, { passive: false });

        canvas.addEventListener('touchend', handleEnd);

        canvas.addEventListener('mousedown', (e) => handleStart(e.clientX, e.clientY));
        window.addEventListener('mousemove', (e) => handleMove(e.clientX, e.clientY));
        window.addEventListener('mouseup', handleEnd);

        // Обновление сердечек здоровья в HUD
        function updateHeartsUI() {
            let heartsStr = '';
            for (let i = 0; i < hero.maxHp; i++) {
                heartsStr += i < hero.hp ? '❤️' : '🖤';
            }
            heartsDisplay.textContent = heartsStr;
        }

        // Создание всплывающего текста (+10, ЩИТ!, СУПЕР-ЛУЧ!)
        function spawnFloatingText(x, y, text, color) {
            floatingTexts.push({
                x: x,
                y: y,
                text: text,
                color: color,
                life: 45,
                vy: -1.5
            });
        }

        // Создание взрыва частиц
        function createExplosion(x, y, color, count = 18) {
            for (let i = 0; i < count; i++) {
                const angle = Math.random() * Math.PI * 2;
                const speed = Math.random() * 5 + 1.5;
                particles.push({
                    x: x,
                    y: y,
                    vx: Math.cos(angle) * speed,
                    vy: Math.sin(angle) * speed,
                    radius: Math.random() * 4 + 2,
                    color: color,
                    life: Math.random() * 25 + 15,
                    maxLife: 40
                });
            }
        }

        // Выстрел лазерами из глаз супергероя
        function shootLasers() {
            const eyeOffset = 6;
            // Левый и правый глаз
            lasers.push({
                x: hero.x - eyeOffset,
                y: hero.y - 18,
                vx: 0,
                vy: -15,
                width: 4,
                height: 22,
                damage: 1,
                color: '#ff2a5f'
            });
            lasers.push({
                x: hero.x + eyeOffset,
                y: hero.y - 18,
                vx: 0,
                vy: -15,
                width: 4,
                height: 22,
                damage: 1,
                color: '#ff2a5f'
            });

            // Если активен супер-режим — добавляем боковые лучи
            if (hero.tripleLaserTimer > 0) {
                lasers.push({
                    x: hero.x - 14,
                    y: hero.y - 10,
                    vx: -3,
                    vy: -14,
                    width: 4,
                    height: 20,
                    damage: 1,
                    color: '#facc15'
                });
                lasers.push({
                    x: hero.x + 14,
                    y: hero.y - 10,
                    vx: 3,
                    vy: -14,
                    width: 4,
                    height: 20,
                    damage: 1,
                    color: '#facc15'
                });
            }
        }

        // Генерация комет разных типов
        function spawnComet() {
            const rand = Math.random();
            let type = 'NORMAL';
            let radius = Math.random() * 12 + 18;
            let speed = Math.random() * 2 + 2.5 + (wave * 0.35);
            let hp = 2 + Math.floor(wave / 3);
            let color = '#f97316';
            let coreColor = '#fef08a';

            if (rand < 0.22 && wave >= 2) {
                // Огненная быстрая комета
                type = 'FAST';
                radius = 15;
                speed += 2.8;
                hp = 1;
                color = '#ef4444';
                coreColor = '#ffffff';
            } else if (rand > 0.82 && wave >= 2) {
                // Гигантский ледяной астероид
                type = 'GIANT';
                radius = 36;
                speed *= 0.65;
                hp = 6 + wave;
                color = '#38bdf8';
                coreColor = '#e0f2fe';
            }

            // Генерируем неровную форму камня
            const vertices = [];
            const numPoints = 10;
            for (let i = 0; i < numPoints; i++) {
                const angle = (i / numPoints) * Math.PI * 2;
                const dist = radius * (0.8 + Math.random() * 0.35);
                vertices.push({
                    x: Math.cos(angle) * dist,
                    y: Math.sin(angle) * dist
                });
            }

            comets.push({
                x: Math.random() * (width - radius * 2) + radius,
                y: -radius - 30,
                vx: (Math.random() - 0.5) * 1.5,
                vy: speed,
                radius: radius,
                hp: hp,
                maxHp: hp,
                type: type,
                color: color,
                coreColor: coreColor,
                rotation: Math.random() * Math.PI * 2,
                rotSpeed: (Math.random() - 0.5) * 0.08,
                vertices: vertices
            });
        }

        // Создание бонуса при разрушении кометы
        function spawnPowerup(x, y) {
            const types = ['TRIPLE', 'SHIELD', 'HEAL'];
            const chosen = types[Math.floor(Math.random() * types.length)];
            powerups.push({
                x: x,
                y: y,
                vy: 2.8,
                radius: 16,
                type: chosen,
                pulse: 0
            });
        }

        // Отрисовка Супергероя
        function drawHero() {
            // Эффект мигания при неуязвимости после удара
            if (hero.invulnerable > 0 && Math.floor(frameCount / 4) % 2 === 0) {
                return;
            }

            ctx.save();
            ctx.translate(hero.x, hero.y);
            ctx.rotate(hero.tilt);

            // 1. Развевающийся красный плащ
            hero.capeWave += 0.25;
            const waveOffset = Math.sin(hero.capeWave) * 8;
            ctx.fillStyle = '#dc2626';
            ctx.beginPath();
            ctx.moveTo(-12, -5);
            ctx.lineTo(12, -5);
            ctx.lineTo(22 + waveOffset, 38);
            ctx.lineTo(0, 32 - waveOffset * 0.5);
            ctx.lineTo(-22 + waveOffset, 38);
            ctx.closePath();
            ctx.fill();

            // 2. Тело в синем костюме
            ctx.fillStyle = '#2563eb';
            ctx.beginPath();
            ctx.roundRect(-13, -12, 26, 30, 8);
            ctx.fill();

            // 3. Золотой пояс и эмблема на груди
            ctx.fillStyle = '#facc15';
            ctx.fillRect(-13, 8, 26, 4);
            ctx.beginPath();
            ctx.moveTo(0, -6);
            ctx.lineTo(7, -1);
            ctx.lineTo(0, 5);
            ctx.lineTo(-7, -1);
            ctx.closePath();
            ctx.fill();

            // 4. Вытянутые вперёд руки в полёте
            ctx.fillStyle = '#2563eb';
            ctx.beginPath();
            ctx.roundRect(-17, -24, 6, 18, 3);
            ctx.roundRect(11, -24, 6, 18, 3);
            ctx.fill();

            // Кулаки
            ctx.fillStyle = '#fed7aa';
            ctx.beginPath();
            ctx.arc(-14, -25, 3.5, 0, Math.PI * 2);
            ctx.arc(14, -25, 3.5, 0, Math.PI * 2);
            ctx.fill();

            // 5. Голова и волосы
            ctx.fillStyle = '#fed7aa';
            ctx.beginPath();
            ctx.arc(0, -16, 9, 0, Math.PI * 2);
            ctx.fill();

            ctx.fillStyle = '#1e293b';
            ctx.beginPath();
            ctx.arc(0, -18, 9, Math.PI, Math.PI * 2);
            ctx.fill();

            // 6. Светящиеся красные глаза
            ctx.fillStyle = '#ff2a5f';
            ctx.shadowBlur = 10;
            ctx.shadowColor = '#ff2a5f';
            ctx.beginPath();
            ctx.arc(-3.5, -16, 2, 0, Math.PI * 2);
            ctx.arc(3.5, -16, 2, 0, Math.PI * 2);
            ctx.fill();
            ctx.shadowBlur = 0;

            // 7. Энергетический щит (если активен)
            if (hero.hasShield) {
                ctx.strokeStyle = '#4ade80';
                ctx.lineWidth = 3;
                ctx.shadowBlur = 15;
                ctx.shadowColor = '#4ade80';
                ctx.beginPath();
                ctx.arc(0, 0, 34 + Math.sin(frameCount * 0.15) * 2, 0, Math.PI * 2);
                ctx.stroke();
                ctx.shadowBlur = 0;
            }

            ctx.restore();
        }

        // Отрисовка кометы с огненным хвостом
        function drawComet(c) {
            ctx.save();
            ctx.translate(c.x, c.y);

            // Огненный шлейф позади кометы
            const gradient = ctx.createLinearGradient(0, 0, 0, -c.radius * 2.8);
            gradient.addColorStop(0, c.color);
            gradient.addColorStop(1, 'rgba(0, 0, 0, 0)');
            ctx.fillStyle = gradient;
            ctx.beginPath();
            ctx.moveTo(-c.radius * 0.85, 0);
            ctx.lineTo(0, -c.radius * 2.8);
            ctx.lineTo(c.radius * 0.85, 0);
            ctx.closePath();
            ctx.fill();

            // Вращающееся тело кометы
            ctx.rotate(c.rotation);
            ctx.fillStyle = c.color;
            ctx.beginPath();
            c.vertices.forEach((v, index) => {
                if (index === 0) ctx.moveTo(v.x, v.y);
                else ctx.lineTo(v.x, v.y);
            });
            ctx.closePath();
            ctx.fill();

            // Раскалённое ядро внутри
            ctx.fillStyle = c.coreColor;
            ctx.beginPath();
            ctx.arc(0, 0, c.radius * 0.45, 0, Math.PI * 2);
            ctx.fill();

            ctx.restore();

            // Полоска здоровья для больших комет
            if (c.maxHp > 2 && c.hp < c.maxHp) {
                const barW = c.radius * 1.6;
                const barH = 5;
                ctx.fillStyle = 'rgba(0,0,0,0.6)';
                ctx.fillRect(c.x - barW / 2, c.y - c.radius - 12, barW, barH);
                ctx.fillStyle = '#22c55e';
                ctx.fillRect(c.x - barW / 2, c.y - c.radius - 12, barW * (c.hp / c.maxHp), barH);
            }
        }

        // Отрисовка бонусов
        function drawPowerup(p) {
            p.pulse += 0.1;
            const r = p.radius + Math.sin(p.pulse) * 2.5;
            ctx.save();
            ctx.translate(p.x, p.y);

            let color = '#facc15';
            let symbol = '⚡';
            if (p.type ===
