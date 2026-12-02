import zipfile
import os

html_content = """<!DOCTYPE html>
<!-- saved from url=(0049)file:///C:/Users/san/Downloads/ice-coin-dash.html -->
<html lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
 
<meta name="viewport" content="width=device-width, initial-scale=1.0">
 <title>Ice Coin Dash</title>
 <style>
 * {
 box-sizing: border-box;
 margin: 0;
 padding: 0;
 user-select: none;
 }
 body {
 background-color: #0b132b;
 color: #ffffff;
 font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
 display: flex;
 flex-direction: column;
 align-items: center;
 justify-content: center;
 min-height: 100vh;
 overflow: hidden;
 }
 .game-wrapper {
 position: relative;
 display: flex;
 flex-direction: column;
 align-items: center;
 gap: 12px;
 }
 canvas {
 background-color: rgb(15, 30, 55);
 border: 4px solid rgb(120, 220, 255);
 border-radius: 12px;
 box-shadow: 0 0 25px rgba(120, 220, 255, 0.25);
 max-width: 95vw;
 height: auto;
 display: block;
 touch-action: none;
 }
 .controls-hint {
 font-size: 14px;
 color: #a0c4ff;
 text-align: center;
 }
 </style>
</head>
<body>
 <div class="game-wrapper">
 <canvas id="gameCanvas" width="640" height="440"></canvas>
 <div class="controls-hint">
 Move: <strong>WASD</strong> / <strong>Arrow Keys</strong> (or Touch/Drag on Mobile) &nbsp;|&nbsp; Restart: <strong>SPACE</strong> / <strong>Click</strong>
 </div>
 </div>

 <script>
 const canvas = document.getElementById("gameCanvas");
 const ctx = canvas.getContext("2d");

 // Game State
 let x = 0;
 let y = 0;
 let vx = 0;
 let vy = 0;
 let score = 0;
 let highScore = 0;
 let timeLeft = 60;
 let roundSaved = false;

 // Streak / Combo
 let streak = 0;
 let streakTimer = 0;
 let lastPoints = 1;

 // Squash, Stretch & Face Expression
 let squishX = 0;
 let squishY = 0;
 let bonkTimer = 0;

 // Top 3 Leaderboard (Saved in browser localStorage)
 let leaderboard = JSON.parse(localStorage.getItem("iceCoinLeaderboard")) || [0, 0, 0];
 highScore = leaderboard[0] || 0;

 // Coin Position
 let coinX = 120;
 let coinY = 60;

 // Collecting Animation
 let animTimer = 0;
 let animX = 0;
 let animY = 0;

 // Input Tracking
 const keys = {};
 window.addEventListener("keydown", (e) => {
 keys[e.code] = true;
 if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", "Space"].includes(e.code)) {
 e.preventDefault();
 }
 if (e.code === "Space" && timeLeft <= 0) {
 resetGame();
 }
 });
 window.addEventListener("keyup", (e) => {
 keys[e.code] = false;
 });

 // Mobile Touch & Mouse Drag Controls
 let pointerActive = false;
 let pointerTargetX = 0;
 let pointerTargetY = 0;

 function updatePointer(clientX, clientY) {
 const rect = canvas.getBoundingClientRect();
 const scaleX = canvas.width / rect.width;
 const scaleY = canvas.height / rect.height;
 const canvasX = (clientX - rect.left) * scaleX;
 const canvasY = (clientY - rect.top) * scaleY;
 pointerTargetX = canvasX - canvas.width / 2;
 pointerTargetY = canvas.height / 2 - canvasY;
 }

 canvas.addEventListener("pointerdown", (e) => {
 if (timeLeft <= 0) {
 resetGame();
 return;
 }
 pointerActive = true;
 updatePointer(e.clientX, e.clientY);
 });
 canvas.addEventListener("pointermove", (e) => {
 if (pointerActive) {
 updatePointer(e.clientX, e.clientY);
 }
 });
 window.addEventListener("pointerup", () => {
 pointerActive = false;
 });

 function resetGame() {
 score = 0;
 timeLeft = 60;
 x = 0;
 y = 0;
 vx = 0;
 vy = 0;
 streak = 0;
 streakTimer = 0;
 squishX = 0;
 squishY = 0;
 animTimer = 0;
 bonkTimer = 0;
 roundSaved = false;
 spawnCoin();
 }

 function spawnCoin() {
 const margin = 60;
 coinX = Math.floor(Math.random() * (canvas.width - margin * 2)) - (canvas.width - margin * 2) / 2;
 coinY = Math.floor(Math.random() * (canvas.height - margin * 2)) - (canvas.height - margin * 2) / 2;
 }

 function update() {
 if (timeLeft > 0) {
 timeLeft -= 1 / 60;

 if (animTimer > 0) animTimer -= 1;
 if (bonkTimer > 0) bonkTimer -= 1;

 if (streakTimer > 0) {
 streakTimer -= 1;
 } else {
 streak = 0;
 }

 squishX *= 0.8;
 squishY *= 0.8;

 // Slower Ice Acceleration
 const accel = 0.22;
 if (keys["KeyA"] || keys["ArrowLeft"]) vx -= accel;
 if (keys["KeyD"] || keys["ArrowRight"]) vx += accel;
 if (keys["KeyW"] || keys["ArrowUp"]) vy += accel;
 if (keys["KeyS"] || keys["ArrowDown"]) vy -= accel;

 // Touch / Mouse Drag Steering
 if (pointerActive) {
 const dx = pointerTargetX - x;
 const dy = pointerTargetY - y;
 const dist = Math.hypot(dx, dy);
 if (dist > 5) {
 vx += (dx / dist) * accel;
 vy += (dy / dist) * accel;
 }
 }

 // Ice Friction
 vx *= 0.96;
 vy *= 0.96;

 // Max Speed Cap
 const maxSpeed = 6.5;
 vx = Math.max(-maxSpeed, Math.min(maxSpeed, vx));
 vy = Math.max(-maxSpeed, Math.min(maxSpeed, vy));

 // Apply Velocity
 x += vx;
 y += vy;

 // Bouncy Walls + Wall Squish + Dizzy Face
 const maxX = canvas.width / 2 - 28;
 const maxY = canvas.height / 2 - 28;

 if (x > maxX) {
 x = maxX;
 vx = -vx * 0.8;
 vy += (Math.random() - 0.5) * 3;
 squishX = -16;
 squishY = 16;
 bonkTimer = 22;
 }
 if (x < -maxX) {
 x = -maxX;
 vx = -vx * 0.8;
 vy += (Math.random() - 0.5) * 3;
 squishX = -16;
 squishY = 16;
 bonkTimer = 22;
 }
 if (y > maxY) {
 y = maxY;
 vy = -vy * 0.8;
 vx += (Math.random() - 0.5) * 3;
 squishY = -16;
 squishX = 16;
 bonkTimer = 22;
 }
 if (y < -maxY) {
 y = -maxY;
 vy = -vy * 0.8;
 vx += (Math.random() - 0.5) * 3;
 squishY = -16;
 squishX = 16;
 bonkTimer = 22;
 }

 // Coin Collection Check
 if (Math.hypot(x - coinX, y - coinY) < 34) {
 streak += 1;
 streakTimer = 180; // 3 seconds
 lastPoints = streak;
 score += lastPoints;

 if (score > highScore) {
 highScore = score;
 }

 animX = coinX;
 animY = coinY;
 animTimer = 25;
 squishX = 14;
 squishY = 14;

 spawnCoin();
 }
 } else {
 timeLeft = 0;
 if (!roundSaved) {
 roundSaved = true;
 leaderboard.push(score);
 leaderboard.sort((a, b) => b - a);
 leaderboard = leaderboard.slice(0, 3);
 localStorage.setItem("iceCoinLeaderboard", JSON.stringify(leaderboard));
 }
 }
 }

 // Convert center-origin coordinates to canvas coordinates
 function toScreenX(gx) {
 return canvas.width / 2 + gx;
 }
 function toScreenY(gy) {
 return canvas.height / 2 - gy;
 }

 function draw() {
 // Background
 ctx.fillStyle = "rgb(15, 30, 55)";
 ctx.fillRect(0, 0, canvas.width, canvas.height);

 // Subtle Ice Grid Lines
 ctx.strokeStyle = "rgba(120, 220, 255, 0.06)";
 ctx.lineWidth = 1;
 for (let gx = 40; gx < canvas.width; gx += 40) {
 ctx.beginPath();
 ctx.moveTo(gx, 0);
 ctx.lineTo(gx, canvas.height);
 ctx.stroke();
 }
 for (let gy = 40; gy < canvas.height; gy += 40) {
 ctx.beginPath();
 ctx.moveTo(0, gy);
 ctx.lineTo(canvas.width, gy);
 ctx.stroke();
 }

 if (timeLeft > 0) {
 // Collecting Animation (Shockwave Ring + Floating +Points)
 if (animTimer > 0) {
 const progress = 25 - animTimer;
 const ringRadius = 14 + progress * 1.8;
 ctx.strokeStyle = `rgba(255, 215, 0, ${animTimer / 25})`;
 ctx.lineWidth = 3;
 ctx.beginPath();
 ctx.arc(toScreenX(animX), toScreenY(animY), ringRadius, 0, Math.PI * 2);
 ctx.stroke();

 ctx.fillStyle = "rgb(255, 240, 100)";
 ctx.font = "bold 20px sans-serif";
 ctx.textAlign = "center";
 ctx.fillText("+" + lastPoints, toScreenX(animX), toScreenY(animY + 18 + progress * 1.1));
 }

 // Draw Coin
 const cx = toScreenX(coinX);
 const cy = toScreenY(coinY);
 ctx.fillStyle = "rgb(255, 215, 0)";
 ctx.beginPath();
 ctx.arc(cx, cy, 13, 0, Math.PI * 2);
 ctx.fill();
 ctx.strokeStyle = "rgb(255, 245, 160)";
 ctx.lineWidth = 2;
 ctx.stroke();

 // Calculate Squash & Stretch Player Dimensions
 const stretchW = Math.max(24, 42 + (Math.abs(vx) - Math.abs(vy)) * 2.5 + squishX);
 const stretchH = Math.max(24, 42 + (Math.abs(vy) - Math.abs(vx)) * 2.5 + squishY);
 const px = toScreenX(x);
 const py = toScreenY(y);

 // Player Color
 if (animTimer > 15) {
 ctx.fillStyle = "rgb(255, 230, 80)";
 } else if (streak >= 3) {
 ctx.fillStyle = "rgb(255, 140, 0)";
 } else {
 ctx.fillStyle = "rgb(0, 230, 255)";
 }

 // Rounded Cube Body
 ctx.beginPath();
 ctx.roundRect(px - stretchW / 2, py - stretchH / 2, stretchW, stretchH, 8);
 ctx.fill();

 // Reactive Facial Expressions
 const lookX = vx * 1.2;
 const lookY = -vy * 1.2;
 ctx.fillStyle = "rgb(15, 25, 45)";
 ctx.strokeStyle = "rgb(15, 25, 45)";
 ctx.lineWidth = 2.5;
 ctx.lineCap = "round";

 if (bonkTimer > 0) {
 // 1. Dizzy Face (> < eyes + O mouth)
 ctx.beginPath();
 ctx.moveTo(px - 11, py - 8);
 ctx.lineTo(px - 6, py - 4);
 ctx.lineTo(px - 11, py);
 ctx.moveTo(px + 11, py - 8);
 ctx.lineTo(px + 6, py - 4);
 ctx.lineTo(px + 11, py);
 ctx.stroke();

 ctx.beginPath();
 ctx.arc(px, py + 7, 4, 0, Math.PI * 2);
 ctx.stroke();
 } else if (animTimer > 10) {
 // 2. Super Happy Face (^ ^ eyes + big grin)
 ctx.beginPath();
 ctx.moveTo(px - 12 + lookX, py - 2 + lookY);
 ctx.lineTo(px - 8 + lookX, py - 7 + lookY);
 ctx.lineTo(px - 4 + lookX, py - 2 + lookY);
 ctx.moveTo(px + 4 + lookX, py - 2 + lookY);
 ctx.lineTo(px + 8 + lookX, py - 7 + lookY);
 ctx.lineTo(px + 12 + lookX, py - 2 + lookY);
 ctx.stroke();

 ctx.beginPath();
 ctx.arc(px + lookX, py + 4 + lookY, 7, 0, Math.PI);
 ctx.fill();
 } else if (streak >= 3) {
 // 3. Fiery Streak Face (determined brows + wide grin)
 ctx.beginPath();
 ctx.arc(px - 8 + lookX, py - 3 + lookY, 3, 0, Math.PI * 2);
 ctx.arc(px + 8 + lookX, py - 3 + lookY, 3, 0, Math.PI * 2);
 ctx.fill();

 ctx.beginPath();
 ctx.moveTo(px - 13 + lookX, py - 9 + lookY);
 ctx.lineTo(px - 4 + lookX, py - 6 + lookY);
 ctx.moveTo(px + 13 + lookX, py - 9 + lookY);
 ctx.lineTo(px + 4 + lookX, py - 6 + lookY);
 ctx.stroke();

 ctx.fillRect(px - 7 + lookX, py + 4 + lookY, 14, 5);
 } else {
 // 4. Cute Smiling Face
 ctx.beginPath();
 ctx.arc(px - 8 + lookX, py - 4 + lookY, 3, 0, Math.PI * 2);
 ctx.arc(px + 8 + lookX, py - 4 + lookY, 3, 0, Math.PI * 2);
 ctx.fill();

 ctx.beginPath();
 ctx.arc(px + lookX, py + 2 + lookY, 6, 0.15 * Math.PI, 0.85 * Math.PI);
 ctx.stroke();
 }

 // Top HUD Bar
 ctx.font = "bold 18px sans-serif";
 ctx.textAlign = "left";
 ctx.fillStyle = "#ffffff";
 ctx.fillText("Coins: " + score, 22, 32);

 ctx.textAlign = "center";
 ctx.fillStyle = "rgb(0, 255, 150)";
 ctx.fillText("Best: " + highScore, canvas.width / 2, 32);

 ctx.textAlign = "right";
 ctx.fillStyle = "rgb(255, 220, 80)";
 ctx.fillText("Time: " + Math.ceil(timeLeft) + "s", canvas.width - 22, 32);

 // Active Streak Banner & Shrinking Timer Bar
 if (streak > 1) {
 ctx.textAlign = "center";
 ctx.font = "bold 15px sans-serif";
 ctx.fillStyle = "rgb(255, 160, 50)";
 ctx.fillText("STREAK x" + streak + "!", canvas.width / 2, 58);

 const barWidth = (streakTimer / 180) * 120;
 ctx.fillRect(canvas.width / 2 - barWidth / 2, 65, barWidth, 5);
 }
 } else {
 // Game Over & Top 3 Scoreboard Screen
 ctx.textAlign = "center";
 ctx.font = "bold 36px sans-serif";
 ctx.fillStyle = "rgb(255, 85, 85)";
 ctx.fillText("TIME'S UP!", canvas.width / 2, 95);

 ctx.font = "bold 22px sans-serif";
 ctx.fillStyle = "#ffffff";
 ctx.fillText("Your Score: " + score, canvas.width / 2, 135);

 // Scoreboard Card
 const boxW = 280;
 const boxH = 155;
 const boxX = canvas.width / 2 - boxW / 2;
 const boxY = 160;

 ctx.fillStyle = "rgb(25, 42, 75)";
 ctx.strokeStyle = "rgb(255, 215, 0)";
 ctx.lineWidth = 3;
 ctx.beginPath();
 ctx.roundRect(boxX, boxY, boxW, boxH, 10);
 ctx.fill();
 ctx.stroke();

 ctx.font = "bold 18px sans-serif";
 ctx.fillStyle = "rgb(255, 215, 0)";
 ctx.fillText("TOP 3 SCOREBOARD", canvas.width / 2, boxY + 32);

 ctx.font = "bold 17px sans-serif";
 ctx.fillStyle = "#ffffff";
 ctx.fillText("1st: " + leaderboard[0] + " coins", canvas.width / 2, boxY + 68);

 ctx.fillStyle = "rgb(210, 210, 210)";
 ctx.fillText("2nd: " + leaderboard[1] + " coins", canvas.width / 2, boxY + 100);

 ctx.fillStyle = "rgb(205, 155, 105)";
 ctx.fillText("3rd: " + leaderboard[2] + " coins", canvas.width / 2, boxY + 132);

 ctx.font = "bold 18px sans-serif";
 ctx.fillStyle = "rgb(0, 215, 255)";
 ctx.fillText("Press SPACE or Click to Play Again", canvas.width / 2, 365);
 }
 }

 function gameLoop() {
 update();
 draw();
 requestAnimationFrame(gameLoop);
 }

 gameLoop();
 </script>


</body></html>
"""

html_filename = "index.html"
zip_filename = "ice-coin-dash.zip"

with open(html_filename, "w", encoding="utf-8") as f:
    f.write(html_content)

with zipfile.ZipFile(zip_filename, "w", zipfile.ZIP_DEFLATED) as zipf:
    zipf.write(html_filename)

print("Created:", zip_filename)
