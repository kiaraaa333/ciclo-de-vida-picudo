<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Ciclo de Vida del Picudo Rojo - Stark 3.1 Offline</title>
<style>
body { font-family: 'Comic Sans MS', cursive, sans-serif; margin:0; padding:0; background: linear-gradient(to bottom, #f7ffe0, #c1f0c1); text-align:center; overflow:hidden; }
h1 { color:#b22222; margin:0; padding:15px; background:#ff6666; box-shadow:0 4px 8px rgba(0,0,0,0.3);}
p { font-size:18px; margin-top:15px; }
.container { display:flex; justify-content:center; flex-wrap:wrap; gap:20px; margin-top:20px; position:relative; }
.dropzone { width:120px; height:120px; border:3px dashed #333; border-radius:15px; display:flex; align-items:center; justify-content:center; font-weight:bold; font-size:16px; transition:0.3s; background:#fff; position: relative; overflow:hidden; }
.dropzone.correcto { border:3px solid green; background:#e6ffe6; transform:scale(1.05);}
.dropzone.incorrecto { border:3px solid red; background:#ffe6e6; transform:scale(1.05);}
.dropzone span.guia { position:absolute; font-size:12px; color:#888; top:5px; left:5px;}
.item { width:100px; cursor:grab; border-radius:12px; transition: transform 0.2s; position:absolute; }
.item:active { transform: scale(1.2) rotate(10deg);}
.item.animate { animation: vibrar 0.8s infinite alternate; }
@keyframes vibrar { 0%{transform: translate(0,0);} 50%{transform: translate(2px,-2px);} 100%{transform: translate(-2px,2px);} }
#mensaje { margin-top:20px; font-size:20px; font-weight:bold;}
#menu {position:fixed;top:0;left:0;width:100%;height:100%;background:linear-gradient(to bottom right,#ffcccc,#ccffcc); display:flex; flex-direction:column; align-items:center; justify-content:center; z-index:1000;}
#menu h1{background:none;color:#333; font-size:40px; margin-bottom:20px; box-shadow:none;}
#menu button{ padding:15px 30px; font-size:20px; border:none; border-radius:12px; background:#ff6666; color:white; cursor:pointer; transition:0.3s;}
#menu button:hover{ background:#ff4444; transform:scale(1.1);}
#victoria {display:none; position:fixed;top:0;left:0;width:100%;height:100%; background:rgba(255,255,255,0.95); flex-direction:column; align-items:center; justify-content:center; z-index:2000;}
#victoria h1{font-size:50px; color:green;}
#victoria button{ padding:15px 25px; font-size:20px; margin-top:20px; border:none; border-radius:12px; background:#ff6666; color:white; cursor:pointer;}
#victoria button:hover{ background:#ff4444; transform:scale(1.1);}
.confeti { position: absolute; width:10px; height:10px; top:0; border-radius:50%; animation: caer linear infinite; }
@keyframes caer { 0%{top:-10px; transform: rotate(0deg);} 100%{top:100%; transform: rotate(360deg);} }
audio{ display:none;}
</style>
</head>
<body>

<audio id="bgmusic" loop autoplay>
  <source src="SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>
<audio id="ambient" loop>
  <source src="ambient.mp3" type="audio/mpeg">
</audio>

<div id="menu">
  <h1>🌴 Ciclo de Vida del Picudo Rojo 🪲 - Stark 3.1 Offline</h1>
  <p>Arrastrá las etapas mientras los picudos se mueven y zumban 😎</p>
  <button onclick="iniciarJuego()">Jugar</button>
</div>

<div id="juego" style="display:none;">
  <h1>🌴 Ciclo de vida del Picudo Rojo 🪲</h1>
  <p>Arrastrá cada etapa a su lugar correcto</p>

  <div class="container">
    <div class="dropzone" data-etapa="huevo"><span class="guia">1° Huevo</span></div>
    <div class="dropzone" data-etapa="larva"><span class="guia">2° Larva</span></div>
    <div class="dropzone" data-etapa="pupa"><span class="guia">3° Pupa</span></div>
    <div class="dropzone" data-etapa="adulto"><span class="guia">4° Adulto</span></div>
  </div>

  <img src="huevo.png" class="item animate" id="huevo" style="z-index:5;">
  <img src="larva.png" class="item animate" id="larva" style="z-index:5;">
  <img src="pupa.png" class="item animate" id="pupa" style="z-index:5;">
  <img src="adulto.png" class="item animate" id="adulto" style="z-index:10;">

  <div id="mensaje"></div>
</div>

<div id="victoria" class="container">
  <h1>🎉 ¡GANASTE! 🎉</h1>
  <p>¡Sos un experto en el ciclo del picudo rojo! 🪲🌴</p>
  <button onclick="reiniciarJuego()">Jugar de nuevo</button>
</div>

<script>
let correctos=0;
const items=document.querySelectorAll('.item');
const dropzones=document.querySelectorAll('.dropzone');
const victoria=document.getElementById("victoria");
const bgmusic=document.getElementById("bgmusic");
const ambient=document.getElementById("ambient");

const correctSound=new Audio("correct.mp3");
const wrongSound=new Audio("wrong.mp3");
const applause=new Audio("applause.mp3");

// sonidos por etapa
const etapaSounds={
  huevo:new Audio("huevo.mp3"),
  larva:new Audio("larva.mp3"),
  pupa:new Audio("pupa.mp3"),
  adulto:new Audio("adulto.mp3")
};

const posicionesIniciales = {
  huevo: {left: "10%", top: "10%"},
  larva: {left: "30%", top: "10%"},
  pupa: {left: "50%", top: "10%"},
  adulto: {left: "70%", top: "10%"}
};

function iniciarJuego(){
  document.getElementById("menu").style.display="none";
  document.getElementById("juego").style.display="block";
  bgmusic.volume=0.2; bgmusic.play();
  ambient.volume=0.2; ambient.play();
  items.forEach(i=>{
    i.style.left = posicionesIniciales[i.id].left;
    i.style.top = posicionesIniciales[i.id].top;
  });
}

// permitir arrastrar y sonidos por mouseover
items.forEach(item=>{
  item.draggable=true;
  item.addEventListener('dragstart', e=>{ e.dataTransfer.setData('id', item.id); });
  item.addEventListener('mouseover', ()=>{ etapaSounds[item.id].play(); });
});

dropzones.forEach(zone=>{
  zone.addEventListener('dragover', e=>e.preventDefault());
  zone.addEventListener('drop', e=>{
    const id=e.dataTransfer.getData('id');
    const dragged=document.getElementById(id);
    if(zone.dataset.etapa===id){
      zone.innerHTML=""; zone.appendChild(dragged);
      zone.classList.remove("incorrecto"); zone.classList.add("correcto");
      correctSound.play();
      document.getElementById("mensaje").innerText="✅ Correcto!";
      correctos++;
      if(correctos===4){ setTimeout(mostrarVictoria,500);}
    }else{
      zone.classList.add("incorrecto"); wrongSound.play();
      document.getElementById("mensaje").innerText="❌ Ese no es el lugar correcto";
    }
  });
});

function mostrarVictoria(){
  victoria.style.display="flex"; applause.play();
  for(let i=0;i<100;i++){
    const c=document.createElement("div");
    c.classList.add("confeti");
    c.style.background=["#f00","#0f0","#00f","#ff0","#f0f","#f80"][Math.floor(Math.random()*6)];
    c.style.left=Math.random()*100+"%";
    c.style.width=c.style.height=(Math.random()*10+5)+"px";
    c.style.animationDuration=(Math.random()*2+2)+"s";
    victoria.appendChild(c);
    setTimeout(()=>{c.remove();},5000);
  }
}

function reiniciarJuego(){
  correctos=0;
  document.getElementById("juego").style.display="block";
  victoria.style.display="none";
  document.getElementById("mensaje").innerText="";
  dropzones.forEach(zone=>{
    zone.classList.remove("correcto","incorrecto");
    zone.innerHTML=`<span class="guia">${zone.dataset.etapa==="huevo"?"1° Huevo":zone.dataset.etapa==="larva"?"2° Larva":zone.dataset.etapa==="pupa"?"3° Pupa":"4° Adulto"}</span>`;
  });
  items.forEach(i=>{
    document.body.appendChild(i);
    i.style.left = posicionesIniciales[i.id].left;
    i.style.top = posicionesIniciales[i.id].top;
  });
}
</script>

</body>
</html>
