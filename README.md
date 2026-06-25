<!DOCTYPE html>

<html lang="es">

<head>

<meta charset="UTF-8" />

<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />

<title>Plaque Run: Sonrisa en Movimiento</title>

<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>

:root{

  --enamel:#EAF6F6;

  --enamel-deep:#CFEFEA;

  --dentin:#0E3B43;

  --dentin-soft:#155059;

  --plaque:#C7D94B;

  --plaque-dark:#9CB22E;

  --reveal:#E8487C;

  --reveal-soft:#FBD3E2;

  --mint:#2FBF9F;

  --gold:#F4B740;

  --danger:#D94F30;

  --gum:#F6C9D6;

  --gum-deep:#E89BB4;

  --font-display:'Fredoka', sans-serif;

  --font-body:'Inter', sans-serif;

}

*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}

html,body{height:100%;margin:0}

body{

  background:var(--dentin);

  display:flex;

  justify-content:center;

  align-items:center;

  font-family:var(--font-body);

}

#game{

  position:relative;

  width:min(480px,100vw);

  height:min(900px,100svh);

  overflow:hidden;

  background:linear-gradient(180deg,var(--enamel),var(--gum));

}

/* ENTITIES */

#entities{position:absolute;inset:0}

.entity{

  position:absolute;

  display:flex;

  align-items:center;

  justify-content:center;

  will-change:transform;

  filter:drop-shadow(0 4px 4px rgba(0,0,0,.18));

}

.entity-inner{

  width:100%;

  height:100%;

  display:flex;

  align-items:center;

  justify-content:center;

}

/* SARRO FIX */

.entity.type-sarro{

  filter:sepia(.6) saturate(1.4) brightness(.85) drop-shadow(0 4px 4px rgba(0,0,0,.25));

}

.entity.type-sarro .entity-inner{

  animation:wobble 2s ease-in-out infinite;

}

@keyframes wobble{

  0%,100%{transform:rotate(-4deg)}

  50%{transform:rotate(4deg)}

}

/* PLAYER */

#player{

  position:absolute;

  top:76%;

  font-size:38px;

  width:60px;

  height:60px;

}

/* reduced motion */

@media (prefers-reduced-motion:reduce){

  .entity-inner{animation:none!important}

}

</style>

</head>

<body>

<div id="game">

  <div id="entities"></div>

  <div id="player">🪥</div>

</div>

<script>

(function(){

"use strict";

const gameEl=document.getElementById("game");

const entitiesEl=document.getElementById("entities");

const EMOJI={

  food:"🍔",

  bacteria:"🦠",

  candy:"🍬",

  sarro:"🪨",

  tincion:"💧",

  cepillo:"🪥",

  hilo:"🧵",

  dentista:"🦷"

};

const SIZE={

  sarro:72, food:50, bacteria:46, candy:42,

  tincion:46, cepillo:48, hilo:48, dentista:54

};

let entities=[];

let laneCount=3;

let playerLane=1;

let lastTime=null;

function laneX(lane){

  return (lane+0.5)*(gameEl.clientWidth/laneCount);

}

/* SPAWN */

function spawn(){

  const type=Math.random()>0.7?"sarro":"food";

  const lane=Math.floor(Math.random()*3);

  const el=document.createElement("div");

  el.className="entity type-"+type;

  const inner=document.createElement("div");

  inner.className="entity-inner";

  inner.textContent=EMOJI[type];

  el.appendChild(inner);

  const size=SIZE[type]||50;

  el.style.width=size+"px";

  el.style.height=size+"px";

  el.style.left=laneX(lane)-size/2+"px";

  el.style.transform="translate3d(0,-60px,0)";

  entitiesEl.appendChild(el);

  entities.push({

    el,

    lane,

    y:-60,

    size,

    speed:2+Math.random()*2

  });

}

/* UPDATE */

function update(dt){

  const h=gameEl.clientHeight;

  for(let i=entities.length-1;i>=0;i--){

    const e=entities[i];

    e.y+=e.speed*dt*120;

    e.el.style.transform=`translate3d(0,${e.y}px,0)`;

    if(e.y>h){

      e.el.remove();

      entities.splice(i,1);

    }

  }

}

/* LOOP */

function loop(ts){

  if(!lastTime) lastTime=ts;

  const dt=(ts-lastTime)/16;

  lastTime=ts;

  if(Math.random()<0.05) spawn();

  update(dt);

  requestAnimationFrame(loop);

}

requestAnimationFrame(loop);

})();

</script>

</body>

</html>
