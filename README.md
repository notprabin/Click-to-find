<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rose Day Surprise</title>
<style>
html, body {
  margin: 0; padding: 0;
  font-family: Arial, sans-serif;
  overflow: hidden;
  width: 100%; height: 100%;
  background: maroon;
  color: #FF0000; /* bright red text */
  position: relative;
}

/* Screens */
.screen {
  position: absolute; top:0; left:0;
  width:100%; height:100%;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  transition: all 0.5s ease;
}
.hidden { display: none; }

/* Permanent background emojis container */
#bgLayer {
  position: absolute;
  top:0; left:0; width:100%; height:100%;
  z-index: 0;
  pointer-events: none;
}

/* Permanent emojis */
.bg-emoji {
  position: absolute;
  font-size: 25px;
  pointer-events: none;
  user-select: none;
}

/* Buttons */
button {
  background: pink;
  color: #FF0000;
  padding: 10px 20px;
  margin: 10px;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
  position: relative;
  z-index: 1;
}

/* Main interactive text */
#mainText { font-size: 18px; margin-top: 10px; z-index: 1; }

/* Floating emojis */
.floating {
  position: absolute;
  pointer-events: none;
  user-select: none;
  z-index: 9999;
  font-size: 25px;
  animation: floatUp linear;
}

@keyframes floatUp {
  0% { transform: translateY(0); opacity: 1; }
  100% { transform: translateY(-120vh); opacity: 0; }
}
</style>
</head>
<body>

<!-- Permanent emoji background -->
<div id="bgLayer"></div>

<!-- Background music -->
<audio id="bgMusic" loop>
  <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg">
</audio>

<!-- Screen 1 -->
<div id="screen1" class="screen">
  <h1>Happy Rose Day Jenika 🌹</h1>
  <p>If you wish to continue, click YES. If you don’t, click NO.</p>
  <div>
    <button id="startYes">YES</button>
    <button id="startNo">NO</button>
  </div>
  <p id="startMsg"></p>
</div>

<!-- Screen 2 -->
<div id="screen2" class="screen hidden">
  <h1>I knew you would choose me My Love ❤️</h1>
  <p id="mainText">Will you be my Valentine, Jenika?</p>
  <div>
    <button id="yesBtn">YES</button>
    <button id="noBtn">NO</button>
  </div>
</div>

<!-- Screen 3 -->
<div id="screen3" class="screen hidden">
  <h1>💖 I knew you would choose me My Love 💖</h1>
  <button id="celebrateBtn">Celebrate Again</button>
</div>

<script>
const screen1 = document.getElementById("screen1");
const screen2 = document.getElementById("screen2");
const screen3 = document.getElementById("screen3");
const startYes = document.getElementById("startYes");
const startNo = document.getElementById("startNo");
const startMsg = document.getElementById("startMsg");
const bgMusic = document.getElementById("bgMusic");
const bgLayer = document.getElementById("bgLayer");

const yesBtn = document.getElementById("yesBtn");
const noBtn = document.getElementById("noBtn");
const mainText = document.getElementById("mainText");
const celebrateBtn = document.getElementById("celebrateBtn");

let startYesClicks = 0;
let yesClicks = 0;
let noClicks = 0;

// Questions for screen 2
const questions = [
  "Are you really mine?",
  "Why does your heart choose me?",
  "Do you think of me every day?",
  "Can I be your everything?",
  "Will you always be by my side?",
  "Yay! I love you ❤️"
];

// NO messages
const noMessages = ["Please say yes 🥺❤️","I’ll wait until you say yes ❤️"];

// Function to spawn floating emojis
function spawnFloating(icon){
  const elem = document.createElement("div");
  elem.className = "floating";
  elem.innerText = icon;
  elem.style.left = Math.random() * 100 + "vw";
  elem.style.top = "100vh";
  elem.style.fontSize = (20 + Math.random() * 20) + "px";
  elem.style.animationDuration = (3 + Math.random() * 2) + "s";
  document.body.appendChild(elem);
  setTimeout(() => elem.remove(), 5000);
}

// Function to add permanent emojis without overlapping text/buttons
function addPermanentEmojis(count){
  const icons = ["🌹","💐"];
  const padding = 100; // leave center area for text/buttons
  const screenWidth = window.innerWidth;
  const screenHeight = window.innerHeight;

  for(let i=0;i<count;i++){
    const elem = document.createElement("div");
    elem.className = "bg-emoji";
    elem.innerText = icons[Math.floor(Math.random()*icons.length)];

    // Random positions, avoid center area
    let left, top;
    do{
      left = Math.random() * (screenWidth-30);
      top = Math.random() * (screenHeight-30);
    } while (left > screenWidth/2 - padding && left < screenWidth/2 + padding
             && top > screenHeight/2 - padding && top < screenHeight/2 + padding);

    elem.style.left = left + "px";
    elem.style.top = top + "px";
    elem.style.fontSize = (15 + Math.random()*25) + "px";
    bgLayer.appendChild(elem);
  }
}

// Add more permanent emojis for dense background
addPermanentEmojis(100);

// Continuous floating hearts
setInterval(() => spawnFloating("❤️"), 500);

// Floating roses and bouquets on screen 2 and 3
setInterval(() => {
  if(!screen2.classList.contains("hidden") || !screen3.classList.contains("hidden")){
    const icons = ["🌹","💐"];
    spawnFloating(icons[Math.floor(Math.random()*icons.length)]);
  }
}, 400);

// Screen 1 YES button (6 clicks)
startYes.addEventListener("click", () => {
  if(startYesClicks === 0){ bgMusic.play(); }
  if(startYesClicks < 5){
    const maxX = window.innerWidth - startYes.offsetWidth;
    const maxY = window.innerHeight - startYes.offsetHeight;
    startYes.style.position = "absolute";
    startYes.style.left = Math.random() * maxX + "px";
    startYes.style.top = Math.random() * maxY + "px";
    spawnFloating("❤️");
    startYesClicks++;
  } else if(startYesClicks === 5){
    screen1.classList.add("hidden");
    screen2.classList.remove("hidden");
    startYesClicks++;
  }
});

startNo.addEventListener("click", () => {
  startMsg.innerText = "Oh… maybe next time ❤️";
});

// Screen 2 YES button
yesBtn.addEventListener("click", () => {
  if(yesClicks < 6){
    const maxX = window.innerWidth - yesBtn.offsetWidth;
    const maxY = window.innerHeight - yesBtn.offsetHeight;
    yesBtn.style.position = "absolute";
    yesBtn.style.left = Math.random() * maxX + "px";
    yesBtn.style.top = Math.random() * maxY + "px";
    mainText.innerText = questions[yesClicks];
    spawnFloating("❤️");
    yesClicks++;
  } else if(yesClicks === 6){
    screen2.classList.add("hidden");
    screen3.classList.remove("hidden");
    yesClicks++;
  }
});

// Screen 2 NO button
noBtn.addEventListener("click", () => {
  if(noClicks < 2){
    mainText.innerText = noMessages[noClicks];
    noClicks++;
  }
});

// Celebrate again button
celebrateBtn.addEventListener("click", () => {
  screen3.classList.add("hidden");
  screen1.classList.remove("hidden");
  yesClicks = 0; noClicks = 0; startYesClicks = 0;
  mainText.innerText = "Will you be my Valentine, Jenika?";
  startMsg.innerText = "";
  yesBtn.style.position = "relative";
  startYes.style.position = "relative";
});
</script>

</body>
</html>
