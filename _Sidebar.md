<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Fire Dodge Game</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
 overflow:hidden;
 background:black;
 font-family:Arial;
 color:#fff;
}

/* ===== START SCREEN ===== */
#start{
 position:fixed;
 inset:0;
 background:url("bg.jpg") center/cover no-repeat;
 display:flex;
 flex-direction:column;
 justify-content:center;
 align-items:center;
 z-index:20;
 animation:hide 0.5s forwards;
}

#start h1{
 font-size:64px;
 text-shadow:0 0 20px #000;
 animation:boom 1.5s ease-out;
}
#start p{
 font-size:26px;
 margin-top:10px;
 text-shadow:0 0 15px #000;
}

@keyframes boom{
 0%{transform:scale(.3);opacity:0}
 70%{transform:scale(1.2)}
 100%{transform:scale(1)}
}
@keyframes hide{
 to{opacity:0;visibility:hidden}
}

/* ===== TOP BOX UI ===== */
#ui{
 position:fixed;
 top:10px;
 left:50%;
 transform:translateX(-50%);
 display:flex;
 gap:8px;
 z-index:10;
}

.box{
 background:rgba(0,0,0,.6);
 border:1px solid rgba(255,255,255,.2);
 border-radius:8px;
 padding:6px 10px;
 font-size:13px;
 min-width:70px;
 text-align:center;
}

/* ===== CONTROL BUTTON ===== */
#btn{
 position:fixed;
 width:60px;height:60px;
 border-radius:50%;
 background:radial-gradient(circle,#7ae6ff,#0055ff);
 box-shadow:0 0 25px rgba(0,150,255,.9);
 display:flex;
 align-items:center;
 justify-content:center;
 font-size:26px;
 touch-action:none;
}

/* FIRE UNDER BUTTON */
#btn::after{
 content:"";
 position:absolute;
 bottom:-35px;
 width:45px;height:55px;
 background:radial-gradient(circle at 50% 80%,#fff200 10%,#ff8c00 35%,#ff2a00 60%,transparent 75%);
 animation:fire .15s infinite alternate;
}
@keyframes fire{
 from{transform:scale(.9)}
 to{transform:scale(1.15)}
}

/* FALLING FIRE */
.fire{
 position:absolute;
 top:-80px;
 width:20px;height:80px;
 background:radial-gradient(circle at 50% 70%,#ffd000 10%,#ff6a00 35%,#ff0000 65%,transparent 75%);
 animation:fall linear;
}
@keyframes fall{
 to{transform:translateY(120vh)}
}

/* BLAST */
.blast{
 position:absolute;
 width:60px;height:60px;
 border-radius:50%;
 background:radial-gradient(circle,#fff,#ff6600,transparent 70%);
 animation:blast .3s forwards;
 pointer-events:none;
}
@keyframes blast{
 to{transform:scale(2);opacity:0}
}
</style>
</head>

<body>

<!-- START -->
<div id="start">
 <h1>2026</h1>
 <p>Rahul</p>
</div>

<!-- UI -->
<div id="ui">
 <div class="box">Level<br><b id="level">1</b></div>
 <div class="box">Stars<br><b id="stars">⭐⭐⭐</b></div>
 <div class="box">Score<br><b id="score">0</b></div>
</div>

<div id="btn">🔥</div>

<script>
const btn=document.getElementById("btn");
const levelEl=document.getElementById("level");
const starsEl=document.getElementById("stars");
const scoreEl=document.getElementById("score");

let x=innerWidth/2-30, y=innerHeight-160;
let dragging=false;
let level=1, stars=3, score=0;

/* LOOP */
function loop(){
 btn.style.left=x+"px";
 btn.style.top=y+"px";
 requestAnimationFrame(loop);
}
loop();

/* INPUT */
btn.addEventListener("touchstart",()=>dragging=true);
btn.addEventListener("mousedown",()=>dragging=true);
window.addEventListener("touchend",()=>dragging=false);
window.addEventListener("mouseup",()=>dragging=false);

window.addEventListener("touchmove",move);
window.addEventListener("mousemove",move);

function move(e){
 if(!dragging) return;
 let px=e.touches?e.touches[0].clientX:e.clientX;
 let py=e.touches?e.touches[0].clientY:e.clientY;
 x=px-30; y=py-30;
}

/* SCORE */
function addScore(v){
 score+=v;
 scoreEl.textContent=score;
}

/* FIRE */
function spawnFire(){
 let f=document.createElement("div");
 f.className="fire";
 f.style.left=Math.random()*(innerWidth-20)+"px";
 let speed=1.2;
 f.style.animationDuration=speed+"s";
 document.body.appendChild(f);

 let hit=false;
 let chk=setInterval(()=>{
  let fr=f.getBoundingClientRect();
  let br=btn.getBoundingClientRect();
  if(fr.top<br.bottom&&fr.bottom>br.top&&fr.left<br.right&&fr.right>br.left){
   hit=true;
   loseStar();
   f.remove();clearInterval(chk);
  }
 },20);

 setTimeout(()=>{
  if(!hit) addScore(5);
  f.remove();clearInterval(chk);
 },speed*1000);
}
setInterval(spawnFire,400);

/* LOGIC */
function loseStar(){
 stars--;
 starsEl.textContent="⭐".repeat(stars);
 if(stars<=0){
  alert("Game Over\nScore: "+score);
  stars=3;score=0;
  starsEl.textContent="⭐⭐⭐";
  scoreEl.textContent=0;
 }
}
</script>

</body>
</html>

/* ===== ELEMENTS ===== */
const btn = document.getElementById("btn");
const jet = document.getElementById("jet");
const levelEl = document.getElementById("level");
const starsEl = document.getElementById("stars");
const scoreEl = document.getElementById("score");
const highEl  = document.getElementById("high");

/* ===== STATE ===== */
let x = innerWidth/2 - 30;
let y = innerHeight - 160;

let targetX = x;
let targetY = y;
let dragging = false;

let score = 0;
let stars = 3;
let level = 1;

/* ===== HIGH SCORE ===== */
let highScore = localStorage.getItem("fireHighScore") || 0;
highEl.textContent = highScore;

/* ===== MUSIC (SAFE) ===== */
let ctx, osc, gain, musicStarted=false;
function startMusic(){
 if(musicStarted) return;
 musicStarted=true;
 ctx = new (window.AudioContext||window.webkitAudioContext)();
 osc = ctx.createOscillator();
 gain = ctx.createGain();
 osc.type="triangle";
 osc.frequency.value=140;
 gain.gain.value=0.035;
 osc.connect(gain);
 gain.connect(ctx.destination);
 osc.start();
}
window.addEventListener("touchstart",startMusic,{once:true});
window.addEventListener("mousedown",startMusic,{once:true});

/* ===== INPUT ===== */
btn.addEventListener("touchstart",()=>dragging=true);
btn.addEventListener("mousedown",()=>dragging=true);
window.addEventListener("touchend",()=>dragging=false);
window.addEventListener("mouseup",()=>dragging=false);

window.addEventListener("touchmove",move);
window.addEventListener("mousemove",move);

function move(e){
 if(!dragging) return;
 let px = e.touches ? e.touches[0].clientX : e.clientX;
 let py = e.touches ? e.touches[0].clientY : e.clientY;
 targetX = px - 30;
 targetY = py - 30;
}

/* ===== SCORE & LEVEL ===== */
function addScore(v){
 score += v;
 scoreEl.textContent = score;

 level = Math.floor(score/1000)+1;
 levelEl.textContent = level;

 if(score > highScore){
  highScore = score;
  highEl.textContent = highScore;
  localStorage.setItem("fireHighScore", highScore);
 }
}

/* ===== JET (SMOOTH SPEED BASED) ===== */
function updateJet(){
 let dx = targetX - x;
 let dy = targetY - y;
 let speed = Math.sqrt(dx*dx + dy*dy);
 speed = Math.min(speed, 40);

 let scaleY = 0.6 + speed*0.06;
 let scaleX = 0.9 + speed*0.015;
 let glow   = 10 + speed*2;

 jet.style.transform =
  `translateX(-50%) scale(${scaleX},${scaleY})`;

 jet.style.filter =
  `drop-shadow(0 0 ${glow}px #9ef7ff)
   drop-shadow(0 0 ${glow*0.6}px #00aaff)`;
}

/* ===== MAIN LOOP (NO SHAKE) ===== */
function loop(){
 // smooth lerp (no vibration)
 x += (targetX - x) * 0.22;
 y += (targetY - y) * 0.22;

 x = Math.max(0, Math.min(innerWidth-60, x));
 y = Math.max(100, Math.min(innerHeight-60, y));

 btn.style.left = x+"px";
 btn.style.top  = y+"px";

 updateJet();
 requestAnimationFrame(loop);
}
loop();

/* ===== FIRE ===== */
function spawnFire(){
 let f=document.createElement("div");
 f.className="fire";
 f.style.left=Math.random()*(innerWidth-20)+"px";
 f.style.animationDuration=Math.max(0.8,1.2-level*0.03)+"s";
 document.body.appendChild(f);

 let hit=false;
 let chk=setInterval(()=>{
  let fr=f.getBoundingClientRect();
  let br=btn.getBoundingClientRect();
  if(fr.bottom>br.top && fr.top<br.bottom && fr.right>br.left && fr.left<br.right){
   hit=true;
   stars--;
   starsEl.textContent="⭐".repeat(stars);
   f.remove(); clearInterval(chk);
   if(stars<=0) gameOver();
  }
 },16);

 setTimeout(()=>{
  if(!hit) addScore(5);
  f.remove(); clearInterval(chk);
 },1500);
}

/* ===== SALT-LIKE ICE RAIN ===== */
function spawnIceGrain(){
 let i=document.createElement("div");
 i.style.position="absolute";
 i.style.top="-10px";
 i.style.left=Math.random()*innerWidth+"px";
 i.style.width="4px";
 i.style.height="4px";
 i.style.borderRadius="50%";
 i.style.background="rgba(220,245,255,.9)";
 i.style.boxShadow="0 0 6px rgba(180,240,255,.9)";
 document.body.appendChild(i);

 let speed = 3 + Math.random()*2;

 let fall = setInterval(()=>{
  i.style.top = (i.offsetTop + speed) + "px";
  if(i.offsetTop > innerHeight){
   clearInterval(fall);
   i.remove();
  }
 },16);
}

/* ===== SPAWN CONTROL ===== */
setInterval(()=>{
 spawnFire();
},320);

setInterval(()=>{
 for(let k=0;k<4;k++) spawnIceGrain(); // salt rain
},120);

/* ===== GAME OVER ===== */
function gameOver(){
 alert("Game Over\nScore: "+score);
 score=0; stars=3; level=1;
 scoreEl.textContent=0;
 starsEl.textContent="⭐⭐⭐";
 levelEl.textContent=1;
 x=innerWidth/2-30;
 y=innerHeight-160;
 targetX=x; targetY=y;
}

![alt](url)