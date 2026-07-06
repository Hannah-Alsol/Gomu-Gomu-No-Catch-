<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gomu Gomu no Catch!</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            /* Webpage Background Wallpaper remains your custom image */
            background: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.6)), url('file:///C:/Users/admin/Pictures/ONE%20PIECE.jpg') no-repeat center center fixed;
            background-size: cover;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            color: #fff;
            overflow: hidden;
        }

        h1 {
            margin: 5px 0 15px 0;
            font-size: 2.5rem;
            color: #f4d068;
            text-shadow: 3px 3px 0px #d9383a, 5px 5px 15px rgba(0,0,0,0.6);
            letter-spacing: 2px;
        }

        #game-container {
            position: relative;
            box-shadow: 0 25px 60px rgba(0,0,0,0.85);
            border-radius: 12px;
            overflow: hidden;
            border: 4px solid #f4d068;
            background: #97d7ff;
            width: 850px;
            height: 500px;
        }

        #ui-bar {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 15px 25px;
            box-sizing: border-box;
            font-weight: bold;
            font-size: 1.3rem;
            pointer-events: none;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.9);
            z-index: 10;
        }

        .ui-element {
            background: rgba(20, 20, 25, 0.8);
            padding: 5px 15px;
            border-radius: 20px;
            border: 1px solid rgba(255,255,255,0.2);
        }

        #score-val {
            color: #4cd137;
        }

        canvas {
            display: block;
            cursor: crosshair;
            position: absolute;
            top: 0;
            left: 0;
            z-index: 1;
        }

        .highlight {
            color: #f4d068;
            font-weight: bold;
        }

        /* Overlay Screens inside the game container */
        .overlay-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.85);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 20;
            transition: opacity 0.3s ease;
            text-align: center;
            padding: 20px;
            box-sizing: border-box;
        }

        .menu-box {
            background: rgba(20, 20, 25, 0.95);
            border: 3px solid #f4d068;
            border-radius: 15px;
            padding: 30px 40px;
            max-width: 550px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .menu-box h2 {
            font-size: 2.5rem;
            color: #f4d068;
            margin-top: 0;
            margin-bottom: 20px;
            text-shadow: 2px 2px 0px #d9383a;
        }

        .instruction-list {
            text-align: left;
            font-size: 1.1rem;
            line-height: 1.6;
            margin-bottom: 30px;
            color: #e0e0e0;
        }

        .instruction-list li {
            margin-bottom: 10px;
        }

        .action-btn {
            background: #d9383a;
            color: #fff;
            border: 3px solid #f4d068;
            padding: 14px 40px;
            font-size: 1.4rem;
            font-weight: bold;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(217, 56, 58, 0.4);
            transition: transform 0.1s, background 0.2s, box-shadow 0.2s;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .action-btn:hover {
            background: #ff474a;
            transform: scale(1.05);
            box-shadow: 0 7px 20px rgba(217, 56, 58, 0.6);
        }

        #game-over-screen {
            opacity: 0;
            pointer-events: none;
        }

        #game-over-screen.active {
            opacity: 1;
            pointer-events: auto;
        }

        #game-over-screen h2 {
            font-size: 3.5rem;
            color: #d9383a;
            margin-top: 0;
            text-shadow: 2px 2px 0px #fff;
        }

        #instructions-footer {
            margin-top: 20px;
            background: rgba(0, 0, 0, 0.7);
            padding: 8px 20px;
            border-radius: 20px;
            font-size: 0.95rem;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
    </style>
</head>
<body>

    <h1>GOMU GOMU NO CATCH!</h1>

    <div id="game-container">
        <audio id="bg-music" src="file:///C:/Users/admin/Downloads/Luffy%20-%20One%20Piece%20%5BOST%5D.mp3" loop></audio>

        <div id="start-screen" class="overlay-screen">
            <div class="menu-box">
                <h2>Set Sail!</h2>
                <ul class="instruction-list">
                    <li>⚓ Stretch Luffy's arm using your <span class="highlight">Mouse Cursor</span>.</li>
                    <li>🍖 Target drifting Meat (<span class="highlight">10 pts</span>) or Gold (<span class="highlight">25 pts</span>) to grab them.</li>
                    <li>⛵ Once caught, <span class="highlight">drag your cursor back</span> to Luffy in the bottom-left corner to score!</li>
                    <li>💣 Avoid the Marine Bombs! Getting hit costs <span class="highlight">1 Life</span>.</li>
                </ul>
                <button class="action-btn" onclick="pressStart()">Press Start!</button>
            </div>
        </div>

        <div id="game-over-screen" class="overlay-screen">
            <div class="menu-box" style="border-color: #d9383a;">
                <h2>GAME OVER</h2>
                <p style="font-size: 1.4rem; margin-bottom: 25px;">Final Score: <span id="final-score" class="highlight">0</span></p>
                <button class="action-btn" style="background: #f4d068; color: #000000;" onclick="resetGame()">Play Again</button>
            </div>
        </div>

        <div id="ui-bar">
            <div class="ui-element">Score: <span id="score-val">0</span></div>
            <div id="shout-box" style="color: #f4d068; font-style: italic; text-shadow: 2px 2px 4px #000;"></div>
            <div class="ui-element" id="lives-box">❤️❤️❤️</div>
        </div>

        <canvas id="gameCanvas" width="850" height="500"></canvas>
    </div>

    <div id="instructions-footer">
        Catch objects and pull them back to Luffy! Avoid the bombs!
    </div>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreVal = document.getElementById('score-val');
        const livesBox = document.getElementById('lives-box');
        const shoutBox = document.getElementById('shout-box');
        const startScreen = document.getElementById('start-screen');
        const gameOverScreen = document.getElementById('game-over-screen');
        const finalScore = document.getElementById('final-score');
        const bgMusic = document.getElementById('bg-music');

        // Game Configuration & State
        let score = 0;
        let lives = 3;
        let isGameOver = false;
        let isGameStarted = false;
        let spawnContainer = [];
        let frameCount = 0;
        let spawnRate = 70; 

        const luffy = { x: 70, y: 430 };
        let cursor = { x: luffy.x, y: luffy.y };
        let hand = { x: luffy.x, y: luffy.y, elasticity: 0.16 };
        let caughtItem = null;

        const ITEM_TYPES = [
            { icon: '🍖', weight: 0.6, points: 10, type: 'good' },  
            { icon: '🪙', weight: 0.8, points: 25, type: 'good' },  
            { icon: '💣', weight: 1.0, points: 0, type: 'bad' }     
        ];

        canvas.addEventListener('mousemove', (e) => {
            if (!isGameStarted || isGameOver) return;
            const rect = canvas.getBoundingClientRect();
            cursor.x = e.clientX - rect.left;
            cursor.y = e.clientY - rect.top;
        });

        canvas.addEventListener('mouseleave', () => {
            cursor.x = luffy.x;
            cursor.y = luffy.y;
        });

        function spawnObject() {
            const yPos = Math.random() * (canvas.height - 160) + 50;
            const determineTypeIdx = Math.random();
            let chosenType = ITEM_TYPES[0];

            for(let item of ITEM_TYPES) {
                if(determineTypeIdx <= item.weight) {
                    chosenType = item;
                    break;
                }
            }

            spawnContainer.push({
                x: canvas.width + 30,
                y: yPos,
                config: chosenType,
                speed: Math.random() * 2.5 + 2,
                radius: 22,
                angle: 0,
                bobSpeed: Math.random() * 0.05 + 0.02,
                bobRange: Math.random() * 2 + 1
            });
        }

        function pressStart() {
            isGameStarted = true;
            startScreen.style.opacity = '0';
            startScreen.style.pointerEvents = 'none';
            
            bgMusic.play().catch(err => {
                console.log("Audio playback active: ", err);
            });
            
            animate();
        }

        function resetGame() {
            score = 0;
            lives = 3;
            isGameOver = false;
            spawnContainer = [];
            caughtItem = null;
            hand.x = luffy.x;
            hand.y = luffy.y;
            cursor.x = luffy.x;
            cursor.y = luffy.y;
            
            scoreVal.innerText = score;
            livesBox.innerText = '❤️❤️❤️';
            shoutBox.innerText = '';
            gameOverScreen.classList.remove('active');
            
            animate();
        }

        function update() {
            frameCount++;
            if (frameCount % Math.max(30, spawnRate - Math.floor(score/10)) === 0) {
                spawnObject();
            }

            hand.x += (cursor.x - hand.x) * hand.elasticity;
            hand.y += (cursor.y - hand.y) * hand.elasticity;

            let extensionDistance = Math.hypot(hand.x - luffy.x, hand.y - luffy.y);
            if (extensionDistance > 450 && !caughtItem) {
                shoutBox.innerText = "GOMU GOMU NO...";
            } else if (caughtItem) {
                shoutBox.innerText = "PULL IT BACK!";
            } else {
                shoutBox.innerText = "";
            }

            for (let i = spawnContainer.length - 1; i >= 0; i--) {
                let obj = spawnContainer[i];

                if (obj === caughtItem) {
                    obj.x = hand.x;
                    obj.y = hand.y;

                    let distanceToLuffy = Math.hypot(hand.x - luffy.x, hand.y - luffy.y);
                    if (distanceToLuffy < 55) {
                        score += obj.config.points;
                        scoreVal.innerText = score;
                        spawnContainer.splice(i, 1);
                        caughtItem = null;
                    }
                } else {
                    obj.x -= obj.speed;
                    obj.y += Math.sin(obj.angle) * obj.bobRange;
                    obj.angle += obj.bobSpeed;

                    if (obj.x < -40) {
                        spawnContainer.splice(i, 1);
                        continue;
                    }

                    let distanceToHand = Math.hypot(obj.x - hand.x, obj.y - hand.y);
                    if (distanceToHand < obj.radius + 12) {
                        if (obj.config.type === 'bad') {
                            lives--;
                            livesBox.innerText = '❤️'.repeat(lives) + '🖤'.repeat(3 - lives);
                            spawnContainer.splice(i, 1);
                            
                            if (lives <= 0) {
                                isGameOver = true;
                                finalScore.innerText = score;
                                gameOverScreen.classList.add('active');
                            }
                        } else if (!caughtItem) {
                            caughtItem = obj;
                        }
                    }
                }
            }
        }

        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // 1. Light Blue background inside the game box
            ctx.fillStyle = '#97d7ff';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // 2. Styled Ship Deck Platform for Luffy to stand on
            ctx.fillStyle = '#543310';
            ctx.beginPath();
            ctx.moveTo(0, canvas.height - 80);
            ctx.lineTo(130, canvas.height - 50);
            ctx.lineTo(100, canvas.height);
            ctx.lineTo(0, canvas.height);
            ctx.closePath();
            ctx.fill();
            ctx.strokeStyle = '#f4d068';
            ctx.lineWidth = 3;
            ctx.stroke();

            // 3. Elastic Arm
            ctx.lineWidth = 14;
            ctx.strokeStyle = '#eac0a2';
            ctx.lineCap = 'round';
            ctx.lineJoin = 'round';
            ctx.beginPath();
            ctx.moveTo(luffy.x + 5, luffy.y - 25);
            ctx.lineTo(hand.x, hand.y);
            ctx.stroke();
            
            // 4. Fist
            ctx.fillStyle = '#dfaf91';
            ctx.strokeStyle = '#b28163';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.arc(hand.x, hand.y, 13, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();

            // 5. Luffy Character Model
            ctx.fillStyle = '#134e81'; // Shorts
            ctx.fillRect(luffy.x - 12, luffy.y - 12, 24, 15);
            ctx.fillStyle = '#d9383a'; // Red Vest
            ctx.fillRect(luffy.x - 14, luffy.y - 37, 28, 25);
            ctx.fillStyle = '#eac0a2'; // Face mesh
            ctx.beginPath();
            ctx.arc(luffy.x, luffy.y - 47, 11, 0, Math.PI * 2);
            ctx.fill();
            ctx.fillStyle = '#edd177'; // Hat brim
            ctx.beginPath();
            ctx.ellipse(luffy.x, luffy.y - 56, 22, 5, 0, 0, Math.PI * 2);
            ctx.fill();
            ctx.fillStyle = '#d9383a'; // Ribbon line
            ctx.fillRect(luffy.x - 12, luffy.y - 60, 24, 4);
            ctx.fillStyle = '#edd177'; // Straw hat top dome
            ctx.beginPath();
            ctx.arc(luffy.x, luffy.y - 60, 10, Math.PI, 0);
            ctx.fill();

            // 6. Floating Game Items (Meat, Gold, Bombs)
            spawnContainer.forEach(obj => {
                ctx.font = '34px sans-serif';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(obj.config.icon, obj.x, obj.y);
            });
        }

        function animate() {
            if (isGameOver || !isGameStarted) return;
            update();
            draw();
            requestAnimationFrame(animate);
        }

        // Initialize setup drawing natively
        draw();
    </script>
</body>
</html>
