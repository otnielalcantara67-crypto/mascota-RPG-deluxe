
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mascota RPG Deluxe</title>

<style>
* { box-sizing:border-box; }

body {
  margin:0;
  background:#101426;
  color:white;
  font-family:Arial,sans-serif;
}

header {
  background:#202b49;
  padding:18px;
  text-align:center;
  font-size:25px;
  color:#ffd66b;
}

.container {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:20px;
  max-width:1100px;
  margin:25px auto;
  padding:15px;
}

.panel {
  background:#202b40;
  border:1px solid #354568;
  border-radius:18px;
  padding:20px;
  text-align:center;
}

.pet {
  font-size:110px;
  margin:20px;
  animation:bounce 2s infinite;
}

@keyframes bounce {
  50% { transform:translateY(-9px); }
}

.stat {
  text-align:left;
  margin:13px 0;
}

.bar {
  background:#080e1c;
  height:14px;
  border-radius:20px;
  overflow:hidden;
}

.fill {
  height:100%;
  width:100%;
  transition:width .3s;
}

.green { background:#38df87; }
.red { background:#ff5353; }
.yellow { background:#ffd447; }
.blue { background:#4ba9ff; }

button {
  border:0;
  padding:11px 14px;
  margin:5px;
  border-radius:9px;
  background:#6556db;
  color:white;
  cursor:pointer;
  font-weight:bold;
}

button:hover {
  background:#9385ff;
  transform:scale(1.04);
}

button:disabled {
  opacity:.4;
  cursor:not-allowed;
}

.shop-item {
  background:#303d5d;
  padding:12px;
  margin:8px 0;
  border-radius:10px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:8px;
}

#gameArea {
  height:300px;
  background:#101b30;
  border:2px solid #536b9a;
  border-radius:14px;
  position:relative;
  overflow:hidden;
  margin-top:15px;
}

.coin {
  position:absolute;
  font-size:30px;
  background:transparent;
  padding:0;
  margin:0;
  border:0;
  cursor:pointer;
  animation:spin 1s infinite alternate;
}

@keyframes spin {
  from { transform:rotate(-15deg); }
  to { transform:rotate(15deg); }
}

#message {
  background:#303c5b;
  padding:12px;
  border-radius:10px;
  margin-top:15px;
  min-height:40px;
}

.inventory {
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:8px;
}

.inventory span {
  background:#344563;
  padding:8px;
  border-radius:8px;
}

@media(max-width:700px) {
  .container {
    grid-template-columns:1fr;
  }
}
</style>
</head>

<body>

<header>🐉 MASCOTA RPG DELUXE 🐉</header>

<div class="container">

<!-- PANEL DE MASCOTA -->
<section class="panel">

<h2>🐾 Mi mascota</h2>

<div class="pet" id="pet">🥚</div>

<h2 id="petName">Huevo misterioso</h2>

<p>
Nivel: <b id="level">1</b> |
XP: <b id="xp">0</b>/100
</p>

<p>🪙 Monedas: <b id="coins">50</b></p>

<div class="stat">
Hambre
<div class="bar"><div id="hunger" class="fill yellow"></div></div>
</div>

<div class="stat">
Salud
<div class="bar"><div id="health" class="fill red"></div></div>
</div>

<div class="stat">
Felicidad
<div class="bar"><div id="happy" class="fill green"></div></div>
</div>

<div class="stat">
Energía
<div class="bar"><div id="energy" class="fill blue"></div></div>
</div>

<h3>Acciones</h3>

<button onclick="feed()">🍎 Alimentar</button>
<button onclick="playPet()">🎾 Jugar</button>
<button onclick="sleepPet()">💤 Dormir</button>
<button onclick="cleanPet()">🧼 Limpiar</button>

<h3>🎒 Inventario</h3>
<div class="inventory" id="inventory"></div>

<div id="message">¡Tu aventura comienza!</div>

</section>

<!-- PANEL DERECHO -->
<section class="panel">

<h2>🎮 Minijuego: Atrapa monedas</h2>

<p>Haz clic en las monedas para recogerlas.</p>

<p>Tiempo: <b id="timer">30</b> segundos</p>
<p>Monedas ganadas: <b id="earned">0</b></p>

<button id="startGame" onclick="startMiniGame()">
▶ EMPEZAR MINIJUEGO
</button>

<div id="gameArea"></div>

<hr>

<h2>🛒 Tienda de objetos</h2>

<div id="shop"></div>

<h2>🧪 Pociones</h2>

<div class="shop-item">
<span>❤️ Poción de salud (+40)</span>
<button onclick="buy('healthPotion')">20 🪙</button>
</div>

<div class="shop-item">
<span>⚡ Poción de energía (+40)</span>
<button onclick="buy('energyPotion')">20 🪙</button>
</div>

<div class="shop-item">
<span>😊 Poción de felicidad (+40)</span>
<button onclick="buy('happyPotion')">20 🪙</button>
</div>

<h3>🎒 Usar pociones</h3>
<button onclick="useItem('healthPotion')">❤️ Usar salud</button>
<button onclick="useItem('energyPotion')">⚡ Usar energía</button>
<button onclick="useItem('happyPotion')">😊 Usar felicidad</button>

</section>
</div>

<script>

// =============================
// DATOS DEL JUEGO
// =============================

const defaultData = {
  hunger:100,
  health:100,
  happy:100,
  energy:100,
  level:1,
  xp:0,
  coins:50,
  stage:0,
  inventory:{
    apple:2,
    meat:0,
    cake:0,
    healthPotion:0,
    energyPotion:0,
    happyPotion:0
  }
};

function loadGame() {
  try {
    const saved = localStorage.getItem("mascotaRPG");
    if(saved) {
      const data = JSON.parse(saved);
      return {
        ...defaultData,
        ...data,
        inventory:{
          ...defaultData.inventory,
          ...(data.inventory || {})
        }
      };
    }
  } catch(error) {
    console.log("No se pudo cargar la partida");
  }
  return JSON.parse(JSON.stringify(defaultData));
}

let pet = loadGame();

const stages = [
  {emoji:"🥚",name:"Huevo misterioso"},
  {emoji:"🐣",name:"Pollito"},
  {emoji:"🐥",name:"Mascota joven"},
  {emoji:"🐲",name:"Dragón"},
  {emoji:"🐉",name:"Dragón legendario"}
];

const products = [
  {id:"apple",name:"🍎 Manzana",price:10},
  {id:"meat",name:"🥩 Carne",price:20},
  {id:"cake",name:"🎂 Pastel",price:30}
];

function saveGame() {
  localStorage.setItem("mascotaRPG",JSON.stringify(pet));
}

// =============================
// INTERFAZ
// =============================

function updateBar(id,value) {
  document.getElementById(id).style.width =
    Math.max(0,Math.min(100,value))+"%";
}

function update() {
  document.getElementById("pet").textContent =
    stages[pet.stage].emoji;

  document.getElementById("petName").textContent =
    stages[pet.stage].name;

  document.getElementById("level").textContent=pet.level;
  document.getElementById("xp").textContent=pet.xp;
  document.getElementById("coins").textContent=pet.coins;

  updateBar("hunger",pet.hunger);
  updateBar("health",pet.health);
  updateBar("happy",pet.happy);
  updateBar("energy",pet.energy);

  updateInventory();
  saveGame();
}

function showMessage(text) {
  document.getElementById("message").textContent=text;
}

// =============================
// EXPERIENCIA Y EVOLUCION
// =============================

function gainXP(amount) {
  pet.xp+=amount;

  while(pet.xp>=100) {
    pet.xp-=100;
    pet.level++;

    showMessage("🎉 ¡Subiste al nivel "+pet.level+"!");

    if(pet.level%2===0 && pet.stage<4) {
      pet.stage++;
      showMessage(
        "✨ ¡EVOLUCION! Ahora eres "+stages[pet.stage].name
      );
    }

    pet.coins+=10;
  }
}

// =============================
// ALIMENTACION
// =============================

function feed() {
  if(pet.inventory.apple<=0) {
    showMessage("No tienes manzanas. Compra comida.");
    return;
  }

  pet.inventory.apple--;
  pet.hunger=Math.min(100,pet.hunger+25);
  pet.health=Math.min(100,pet.health+3);

  gainXP(10);
  showMessage("🍎 ¡Has alimentado a tu mascota!");
  update();
}

function feedMeat() {
  if(pet.inventory.meat<=0) {
    showMessage("No tienes carne.");
    return;
  }

  pet.inventory.meat--;
  pet.hunger=Math.min(100,pet.hunger+50);
  pet.health=Math.min(100,pet.health+10);

  gainXP(20);
  showMessage("🥩 ¡Tu mascota comió carne!");
  update();
}

function feedCake() {
  if(pet.inventory.cake<=0) {
    showMessage("No tienes pasteles.");
    return;
  }

  pet.inventory.cake--;
  pet.hunger=Math.min(100,pet.hunger+35);
  pet.happy=Math.min(100,pet.happy+30);

  gainXP(15);
  showMessage("🎂 ¡Qué delicioso pastel!");
  update();
}

// =============================
// ACCIONES
// =============================

function playPet() {
  if(pet.energy<15) {
    showMessage("😴 No tienes suficiente energía.");
    return;
  }

  pet.energy-=15;
  pet.happy=Math.min(100,pet.happy+20);
  pet.hunger=Math.max(0,pet.hunger-8);

  gainXP(15);
  showMessage("🎾 ¡Qué divertido!");
  update();
}

function sleepPet() {
  pet.energy=Math.min(100,pet.energy+45);
  pet.health=Math.min(100,pet.health+5);

  showMessage("💤 ¡Has descansado!");
  update();
}

function cleanPet() {
  pet.health=Math.min(100,pet.health+15);
  pet.happy=Math.min(100,pet.happy+15);

  gainXP(10);
  showMessage("🧼 ¡Ahora estás limpio!");
  update();
}

// =============================
// TIENDA
// =============================

function renderShop() {
  const shop=document.getElementById("shop");

  shop.innerHTML="";

  products.forEach(item=>{
    const div=document.createElement("div");
    div.className="shop-item";

    const name=document.createElement("span");
    name.textContent=item.name+" - "+item.price+" 🪙";

    const button=document.createElement("button");
    button.textContent="Comprar";
    button.onclick=()=>buy(item.id);

    div.append(name,button);
    shop.appendChild(div);
  });
}

function buy(id) {
  let item=products.find(p=>p.id===id);

  if(!item) {
    item={
      id:"healthPotion",price:20
    };
    if(id==="energyPotion") item.price=20;
    if(id==="happyPotion") item.price=20;
  }

  if(pet.coins<item.price) {
    showMessage("❌ No tienes suficientes monedas.");
    return;
  }

  pet.coins-=item.price;
  pet.inventory[id]++;

  showMessage("🛒 ¡Objeto comprado!");
  update();
}

// =============================
// INVENTARIO
// =============================

function updateInventory() {
  const box=document.getElementById("inventory");
  box.innerHTML="";

  const names={
    apple:"🍎 Manzana",
    meat:"🥩 Carne",
    cake:"🎂 Pastel",
    healthPotion:"❤️ Salud",
    energyPotion:"⚡ Energía",
    happyPotion:"😊 Felicidad"
  };

  for(let id in pet.inventory) {
    const span=document.createElement("span");
    span.textContent=names[id]+": "+pet.inventory[id];
    box.appendChild(span);
  }
}

// =============================
// USAR OBJETOS
// =============================

function useItem(id) {
  if(pet.inventory[id]<=0) {
    showMessage("❌ No tienes esa poción.");
    return;
  }

  pet.inventory[id]--;

  if(id==="healthPotion") {
    pet.health=Math.min(100,pet.health+40);
    showMessage("❤️ ¡Salud recuperada!");
  }

  if(id==="energyPotion") {
    pet.energy=Math.min(100,pet.energy+40);
    showMessage("⚡ ¡Energía recuperada!");
  }

  if(id==="happyPotion") {
    pet.happy=Math.min(100,pet.happy+40);
    showMessage("😊 ¡Felicidad recuperada!");
  }

  update();
}

// =============================
// MINIJUEGO DE MONEDAS
// =============================

let gameActive=false;
let gameTime=30;
let earned=0;
let timerInterval=null;
let spawnInterval=null;

const area=document.getElementById("gameArea");

function startMiniGame() {
  if(gameActive) return;

  gameActive=true;
  gameTime=30;
  earned=0;

  document.getElementById("earned").textContent=earned;
  document.getElementById("timer").textContent=gameTime;
  document.getElementById("startGame").disabled=true;

  area.innerHTML="";

  spawnCoin();

  spawnInterval=setInterval(spawnCoin,700);

  timerInterval=setInterval(()=>{
    gameTime--;

    document.getElementById("timer").textContent=gameTime;

    if(gameTime<=0) {
      endMiniGame();
    }
  },1000);
}

function spawnCoin() {
  if(!gameActive) return;

  const coin=document.createElement("button");
  coin.className="coin";
  coin.textContent="🪙";

  const maxX=Math.max(0,area.clientWidth-45);
  const maxY=Math.max(0,area.clientHeight-45);

  coin.style.left=Math.random()*maxX+"px";
  coin.style.top=Math.random()*maxY+"px";

  coin.onclick=()=>{
    if(!gameActive) return;

    const reward=Math.floor(Math.random()*5)+1;
    earned+=reward;

    document.getElementById("earned").textContent=earned;

    coin.remove();
  };

  area.appendChild(coin);

  setTimeout(()=>{
    coin.remove();
  },1800);
}

function endMiniGame() {
  gameActive=false;

  clearInterval(timerInterval);
  clearInterval(spawnInterval);

  area.innerHTML="";

  pet.coins+=earned;

  document.getElementById("startGame").disabled=false;

  showMessage(
    "🏆 ¡Minijuego terminado! Ganaste "+earned+" monedas."
  );

  update();
}

// =============================
// SISTEMA DE SUPERVIVENCIA
// =============================

setInterval(()=>{
  pet.hunger=Math.max(0,pet.hunger-2);
  pet.energy=Math.max(0,pet.energy-1);

  if(pet.hunger===0) {
    pet.health=Math.max(0,pet.health-3);
  }

  if(pet.energy===0) {
    pet.happy=Math.max(0,pet.happy-2);
  }

  if(pet.health===0) {
    showMessage("💔 ¡Tu mascota está muy enferma!");
  }

  update();

},15000);

// =============================
// INICIO
// =============================

renderShop();
update();

</script>
</body>
</html>
