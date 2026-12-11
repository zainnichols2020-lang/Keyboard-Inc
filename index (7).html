<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Key Clicker</title>
<style>
:root{color-scheme:dark;font:16px/1.5 system-ui,sans-serif;background:#10131f;color:#f1f1ff}
*{box-sizing:border-box}body{margin:0;padding:16px;background:radial-gradient(ellipse at top,#292e54,transparent 65%)}
main{max-width:900px;margin:auto;padding:clamp(16px,4vw,32px);border:1px solid #394163;border-radius:24px;background:#191d2e}
header,.center{text-align:center}h1{font-size:clamp(2rem,7vw,3.2rem);margin:0}h2{margin:22px 0 8px;font-size:1.35rem}h3{font-size:1rem;margin:0 0 4px}
p,small,label,summary{color:#c4cbe5}p{margin:4px 0 10px}button,input{font:inherit}button{border:0;border-radius:10px;padding:9px 14px;background:#9ca7ff;color:#10131f;font-weight:750;cursor:pointer}
button:hover:not(:disabled){filter:brightness(1.12)}button:disabled{opacity:.48;cursor:not-allowed}button:focus-visible,input:focus-visible,summary:focus-visible,a:focus-visible{outline:3px solid #ffe498;outline-offset:3px}
input:not([type=range]){max-width:100%;min-width:0;padding:9px;border:1px solid #6873ad;border-radius:9px;background:#111526;color:#eef2ff}
summary{cursor:pointer}a{color:#a7cdff}[hidden]{display:none!important}
.card,article{background:#22273b;border:1px solid #414863;border-radius:14px;padding:14px;min-width:0}
section.card{margin:14px 0}section.card>h2:first-child{margin-top:0}
.grid,.list{display:grid;gap:9px}.grid{grid-template-columns:repeat(3,minmax(0,1fr))}.list{margin:8px 0}
.row,.controls,.stats{display:flex;align-items:center;flex-wrap:wrap;gap:10px}.row{justify-content:space-between}.controls,.stats{justify-content:center;margin:10px 0}
.stats span{background:#2b304b;border-radius:9px;padding:4px 9px}.row p{margin:0}.balance-stage{display:grid;grid-template-columns:minmax(0,1fr) minmax(120px,180px);align-items:center;gap:12px}
#balance{font-weight:850;font-size:clamp(2.6rem,9vw,5rem);overflow-wrap:anywhere}aside{font-size:.8rem;text-align:left;background:#111526;border-radius:12px;padding:10px}aside h3{color:#ffe08a}
ol{padding:0;list-style:none}ol li{display:flex;justify-content:space-between;gap:9px;overflow-wrap:anywhere}aside ol{margin:0}
#leaderboardList li{background:#2b304b;border-radius:8px;margin:5px 0;padding:6px 10px}
.fields{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px}.fields label,dialog label{display:grid;gap:4px}
.egg{display:flex;flex-direction:column;gap:8px}.egg button{margin-top:auto}.egg ul{padding-left:20px;font-size:.85rem}
.common{color:#d6dbed}.uncommon{color:#99e5ac}.rare{color:#88c6ff}.epic{color:#d9a8ff}.legendary{color:#ffca75}.mythic{color:#ff9bbe}.secret{color:#ffe27a}
#permanent article{background:linear-gradient(135deg,#10274c,#143863);border-color:#32649c}
#permanent button{background:#2862a0;color:white}
#arena{display:block;width:min(360px,100%);height:auto;margin:10px auto;border:2px solid #6873ad;border-radius:50%;background:#111526}
#orbitDisplay{width:min(200px,90%);aspect-ratio:1;position:relative;margin:12px auto;display:grid;place-items:center}
.ring{position:absolute;border:2px solid #879aff;border-radius:50%;pointer-events:none}.ring::before{content:"";position:absolute;top:-4px;left:50%;width:7px;height:7px;background:#ffe08a;border-radius:50%}
.full .ring{border-color:#77f3ce;box-shadow:0 0 7px #77f3ce}.full .ring::before{display:none}
#orbitCore{font-size:.8rem}.done{border-color:#77d8ac;background:#183b37}
#settingsButton,#safeButton{position:fixed;z-index:2}#settingsButton{top:10px;left:10px;background:#3d8bd9;color:white}#safeButton{right:8px;bottom:8px;padding:5px 9px;opacity:.7}
dialog{width:min(450px,94vw);max-height:90vh;overflow:auto;border:1px solid #818ed1;border-radius:18px;background:#22273b;color:inherit;padding:22px}dialog::backdrop{background:#080b18dd}dialog h2{margin-top:0}dialog label{margin:12px 0}
#settings{background:#eaf8ff;color:#123455}#settings label,#settings p,#settings a{color:#234c70}#reset{background:#a8324a;color:white}
#art{display:block;font-size:4rem}.wiggle{animation:wiggle .5s ease-in-out infinite alternate}@keyframes wiggle{to{transform:rotate(12deg) scale(1.12)}}
.glow{box-shadow:0 0 32px var(--glow,#ab86ff)}footer{margin-top:20px;color:#b0b8d4;text-align:center}
#playlist button:first-child{flex:1;text-align:left;overflow-wrap:anywhere}#playlist .current{background:#575184;color:white}
@media(max-width:650px){body{padding:8px}.grid,.fields{grid-template-columns:1fr}.balance-stage{grid-template-columns:1fr}aside{max-width:220px;width:100%;margin:auto}}
@media(prefers-reduced-motion:reduce){.wiggle{animation:none}}
</style>
</head>
<body>
<button id="settingsButton" aria-label="Open settings">⚙</button>
<button id="safeButton" aria-label="Open secret safe">▣</button>
<main>
<header>
<h1>Key Clicker</h1><p>Press a key or tap the button to earn clicks.</p>
<div class="balance-stage"><div><small>CLICKS</small><br><output id="balance">0</output></div>
<aside><h3>🏆 Top 5</h3><ol id="microList"><li>Connecting…</li></ol></aside></div>
<div class="stats" id="stats"></div><button id="tap">Earn clicks</button><p id="last">Waiting for your first click…</p>
</header>
<section class="card"><h2>Account &amp; Online Leaderboard</h2>
<p>New accounts start with this browser’s current progress if no cloud save exists.</p>
<form id="authForm"><div class="fields">
<label>Username (sign-up only)<input id="username" autocomplete="nickname" maxlength="20" placeholder="3–20 letters, numbers, _"></label>
<label>Email<input id="email" type="email" autocomplete="email" required></label>
<label>Password<input id="password" type="password" autocomplete="current-password" required></label>
</div><div class="controls"><button id="signin" type="submit" disabled>Sign in</button><button id="signup" type="button" disabled>Create account</button></div></form>
<button id="signout" hidden>Sign out</button><p id="authStatus" role="status">Connecting to online services…</p></section>
<section class="card"><div class="row"><h2>🏆 Top Players</h2><button id="reloadScores">Refresh</button></div>
<p>Ranked by best click balance. This is a casual, player-editable leaderboard.</p><ol id="leaderboardList"><li>Connecting…</li></ol></section>
<section class="card center"><h2>🎵 Playlist</h2><label>Add local music files <input id="files" type="file" multiple accept="audio/*"></label>
<div class="controls"><button id="prev">Previous</button><button id="play">Play</button><button id="next">Next</button></div>
<label>Music volume <input id="musicVol" type="range" min="0" max="1" step=".01"><output id="musicPct"></output></label>
<p id="trackName">Add music to start a playlist.</p><div id="playlist" class="list"></div><audio id="music" preload="metadata"></audio></section>
<h2>🥚 Pet Eggs</h2><p>Higher tiers have stronger bonuses. New pets fill available equipment slots automatically.</p><section class="grid" id="eggs"></section>
<h2 id="eqTitle">Equipped Pets</h2><button id="best">Equip Best</button><div class="list" id="equipped"></div>
<h2 id="petTitle">Pet Collection</h2><div class="list" id="collection"></div>
<h2>✨ Pet Fusion</h2><p>Fuse three unequipped copies of the same pet and tier. Each inherited bonus is 50% stronger than the best matching parent bonus.</p><div class="list" id="fusion"></div>
<h2>🧪 Potion Shop</h2><p>2,500 clicks for 2 minutes 30 seconds. Buying again refreshes the timer.</p><section class="grid" id="potions"></section>
<h2>⚽ Ball Arena</h2><section class="card center"><button id="unlockArena">Unlock · 25,000 clicks</button>
<div id="arenaPanel" hidden><p id="arenaInfo"></p><canvas width="360" height="360" id="arena" aria-label="Balls bouncing inside a circle"></canvas><div class="list" id="arenaShop"></div></div></section>
<h2>Shop</h2><nav class="controls" aria-label="Shop sections"><button id="regTab" aria-pressed="true">Upgrades</button><button id="permTab" aria-pressed="false">Rebirth Shop</button></nav>
<div class="list" id="regular"></div><div class="list" id="permanent" hidden></div>
<section class="card center"><h2>Rebirth</h2><p>Earn 10,000 clicks this run to rebirth. Your balance and regular upgrades reset; pets, achievements, arena, orbit, and permanent upgrades stay.</p><p id="progress"></p><button id="rebirth">Rebirth</button></section>
<section class="card center"><h2>🌀 Infinite Orbit</h2><p>Each ring earns 25,000 base clicks per revolution. At speed level 20, each ring pays 25,000 base clicks per second continuously.</p>
<button id="unlockOrbit">Unlock · 10,000,000 clicks</button><div id="orbitPanel" hidden><div id="orbitDisplay"><span id="orbitCore"></span></div><p id="orbitInfo"></p>
<div class="controls"><button id="speedUpgrade"></button><button id="ringUpgrade"></button></div></div></section>
<section class="card"><h2>🏅 Achievements</h2><p id="achProgress"></p><div id="achievements" class="grid"></div></section>
<footer id="saveStatus">Progress saves in this browser.</footer>
</main>
<dialog id="settings"><div class="row"><h2>⚙ Settings</h2><button data-close="settings">Close</button></div>
<label>Sound effects <output id="sfxPct"></output><input id="sfx" type="range" min="0" max="1" step=".01"></label>
<label>Master volume <output id="masterPct"></output><input id="master" type="range" min="0" max="1" step=".01"></label>
<button id="animations"></button><h3>Emergency click reset</h3><p>Only the current balance is reset.</p><button id="reset">Reset current clicks</button>
<h3>Support &amp; contact</h3><p><a href="https://ko-fi.com/zainnichols" target="_blank" rel="noopener noreferrer">Support me on Ko-fi</a></p><p><a href="tel:+19725359449">972-535-9449</a><br><a href="mailto:zainnichols2020@gmail.com">zainnichols2020@gmail.com</a></p></dialog>
<dialog id="safe"><div class="row"><h2>▣ Secret Safe</h2><button data-close="safe">Close</button></div>
<form id="gate"><label>4-digit code<input id="code" type="password" inputmode="numeric" maxlength="4" autocomplete="off"></label><button>Unlock</button><p id="safeMsg" role="status"></p></form>
<div id="adjust" hidden><p>Leave a field blank for the normal game value.</p><div id="adminFields"></div><button id="lock">Lock</button></div></dialog>
<dialog id="result" class="center"><span id="art"></span><h2 id="resultTitle"></h2><p id="resultText"></p><button id="continue" data-close="result">Continue</button></dialog>
<script>
"use strict";
const $=id=>document.getElementById(id);
const fmt=n=>n.toLocaleString(undefined,{maximumFractionDigits:2});
const clamp=(v,a,b)=>Math.min(b,Math.max(a,v));
const num=(v,d=0)=>Number.isFinite(v)&&v>=0?v:d;
const id=()=>globalThis.crypto?.randomUUID?.()||Date.now()+"-"+Math.random();
const node=(tag,text,cls)=>{const n=document.createElement(tag);if(text!=null)n.textContent=text;if(cls)n.className=cls;return n};
const on=(id,fn)=>$(id).addEventListener("click",fn);
const btn=(text,fn)=>{const b=node("button",text);b.type="button";b.onclick=fn;return b};
function row(root,title,desc,action,cls=""){const a=node("article",null,"row"),d=node("div");d.append(node("h3",title,cls),node("p",desc));a.append(d);if(action)a.append(action);root.append(a)}
const SAVE="key-clicker-save-v4",SET="key-clicker-settings-v1",ADM="key-clicker-secret-adjustments-v1";
function read(k){try{return JSON.parse(localStorage.getItem(k))}catch{return null}}
function put(k,v){try{localStorage.setItem(k,JSON.stringify(v));return true}catch{$("saveStatus").textContent="Browser storage unavailable. Keep this tab open.";return false}}
const cfg={sfx:.7,master:1,music:.5,eggAnimations:true,...read(SET)};
for(const k of ["sfx","master","music"])cfg[k]=clamp(num(cfg[k],.5),0,1);
const adminDefs=[["keyClicks","Clicks per key press",0,1e9,.1],["clicksPerSecond","Idle clicks per second",0,1e9,.1],["ballCount","Balls in the arena",1,200,1],["ballSpeed","Ball speed multiplier",.1,10,.1],["bounceClicks","Base clicks per bounce",0,1e9,1]];
const admin={},oldAdmin=read(ADM)||{};
for(const [k,,lo,hi,step] of adminDefs){let v=oldAdmin[k];admin[k]=Number.isFinite(v)?clamp(step===1?Math.floor(v):v,lo,hi):k==="ballSpeed"?1:null}
const rarity=["common","uncommon","rare","epic","legendary","mythic","secret"];
const types=["keyPercent","keyFlat","idlePercent"];
const ranges=[[[.02,.04],[.02,.06],[.02,.05]],[[.04,.08],[.05,.10],[.04,.08]],[[.08,.15],[.10,.20],[.08,.15]],[[.15,.25],[.20,.40],[.15,.25]],[[.25,.45],[.40,.80],[.25,.45]],[[.45,.75],[.80,1.5],[.45,.75]],[[5,10],[25,50],[5,10]]];
const eggs=[
["Sprout","🌱",250,[60,25,10,4,.9,.1],"Button Mouse|Clover Finch|Mossy Turtle|Petal Fox|Bloom Deer|Grove Dragon|Worldroot Kirin","🐭 🐦 🐢 🦊 🦌 🐉 🦄"],
["Starlight","🌙",1000,[45,28,16,8,2.5,.5],"Comet Kitten|Moon Moth|Nebula Pup|Orbit Owl|Nova Stag|Star Phoenix|Eclipse Sphinx","🐱 🦋 🐶 🦉 🦌 🐦‍🔥 🐈‍⬛"],
["Cosmic","🪐",10000,[30,27,20,13,7,3],"Dust Bunny|Asteroid Crab|Quasar Bat|Galaxy Serpent|Void Lion|Cosmic Leviathan|Infinity Axolotl","🐇 🦀 🦇 🐍 🦁 🐋 🫧"],
["Ember","🔥",50000,[25,25,20,15,10,5],"Cinder Cub|Ashen Owl|Flare Fox|Magma Ram|Blaze Tiger|Pyre Dragon|Solar Phoenix","🐻 🦉 🦊 🐏 🐯 🐉 🐦‍🔥"],
["Tide","🌊",250000,[22,23,20,16,12,7],"Ripple Otter|Coral Crab|Tidal Wolf|Pearl Whale|Abyss Serpent|Monsoon Roc|Leviathan Crown","🦦 🦀 🐺 🐋 🐍 🦅 👑"],
["Prism","🔮",1250000,[20,21,20,17,13,9],"Glimmer Moth|Prism Lynx|Crystal Stag|Shimmer Drake|Aurora Swan|Radiant Kirin|Prismatic Oracle","🦋 🐈 🦌 🐉 🦢 🦄 🔮"],
["Thunder","⚡",6250000,[18,20,20,18,14,10],"Spark Mouse|Storm Hawk|Volt Panther|Thunder Elk|Tempest Bear|Skybreaker Dragon|Storm Sovereign","🐭 🦅 🐈‍⬛ 🦌 🐻 🐉 ⚡"],
["Ancient","🗿",31250000,[16,19,20,19,15,11],"Rune Tortoise|Relic Raven|Elder Fox|Glyph Golem|Sage Lion|Mythic Basilisk|World Serpent","🐢 🐦‍⬛ 🦊 🗿 🦁 🦎 🐍"],
["Dream","💤",156250000,[14,18,20,20,16,12],"Cloud Bunny|Dream Finch|Somnia Cat|Velvet Manta|Wishbound Stag|Slumber Dragon|Dreamweaver","🐇 🐦 🐱 🪽 🦌 🐉 💫"],
["Eclipse","🌑",781250000,[12,17,20,21,17,13],"Dusk Bat|Shadow Lynx|Nightmare Wolf|Umbra Stag|Blackstar Raven|Eclipse Wyrm|Dark Matter Fox","🦇 🐈‍⬛ 🐺 🦌 🐦‍⬛ 🐉 🦊"],
["Celestial","🌠",3906250000,[10,16,20,22,18,14],"Meteor Pup|Solar Crane|Lunar Tiger|Comet Whale|Astral Griffin|Heavenly Dragon|Celestial Monarch","🐶 🪶 🐯 🐋 🦅 🐉 👑"],
["Origin","💠",19531250000,[8,15,20,23,19,15],"Origin Sprout|Genesis Fox|Firstlight Owl|Primordial Turtle|Everstar Lion|Origin Dragon|The First Light","🌱 🦊 🦉 🐢 🦁 🐉 🌟"]
].map(([name,icon,cost,odds,names,icons],i)=>({name:name+" Egg",icon,cost,odds,names:names.split("|"),icons:icons.split(" "),tier:i+1}));
const reg=[["clickPower","Stronger Fingers",50,1.7,0],["auto","Auto-Tapper",25,1.5,1],["beacon","Key Beacon",100,1.65,5],["datacenter","Data Center",500,1.8,25],["factory","Click Factory",2500,2,100]];
const perm=[["legacy","Legacy Engine",1,1,20,"+1 permanent idle click/sec"],["market","Market Memory",2,1,5,"5% off regular upgrades per level"],["slots","Pet Slot",5,5,7,"Equip one additional pet"],["fortune","Fortune’s Favor",2,2,10,"Increases rare pet weights"],["secretSeeker","Secret Seeker",3,3,10,"+0.05 percentage points to secret odds"]];
const arenaUp=[["balls","Ball Count",1000,"+1 ball"],["bounce","Cheese Pouch",5000,"+250 clicks per bounce"],["speed","Zoomies",7500,"+10% ball speed"]];
const pot=[["luck","🍀 Luck Potion","Increases rare and secret pet odds."],["clicks","💰 Clicks Potion","+25% click earnings."],["rebirth","✨ Rebirth Potion","Doubles rebirth points."]];
const ach=[
["first","First Spark","Earn your first click.",.02,0,0,g=>g.lifetimeClicks>=1],
["thousand","Pocketful of Clicks","Hold 1,000 clicks.",0,.03,0,g=>g.clicks>=1000],
["million","Million-Click Memory","Earn 1,000,000 lifetime clicks.",.05,0,0,g=>g.lifetimeClicks>=1e6],
["rebirth","A New Beginning","Complete one rebirth.",0,0,1,g=>g.rebirthCount>=1],
["rebirth5","Again and Again","Complete five rebirths.",0,.1,0,g=>g.rebirthCount>=5],
["pets5","Little Companions","Collect five pets.",.05,0,0,g=>g.pets.length>=5],
["pets20","Menagerie","Collect twenty pets.",0,.1,0,g=>g.pets.length>=20],
["eggs6","Egg Collector","Hatch six different egg tiers.",.05,.05,0,g=>g.hatched.length>=6],
["eggs12","Every Kind of Wonder","Hatch all twelve tiers.",.15,0,0,g=>g.hatched.length>=12],
["orbit","Into Orbit","Unlock Infinite Orbit.",.1,0,0,g=>g.orbitUnlocked],
["rings5","Ring Builder","Own five orbit rings.",.1,.1,0,g=>g.orbitUnlocked&&g.ringUpgrades>=4],
["full","Perfect Circle","Reach speed level 20.",.25,0,0,g=>g.orbitUnlocked&&g.speedUpgrades===20]
];
function restore(s){
 s=s&&typeof s==="object"?s:{};
 const g={regular:{},permanent:{},arenaUpgrades:{},potions:{},achievements:{},pets:[],equipped:[]};
 for(const k of ["clicks","runEarned","keysPressed","rebirthPoints","rebirthCount"])g[k]=num(s[k]);
 g.lifetimeClicks=Math.max(num(s.lifetimeClicks),g.clicks,g.runEarned);
 g.bestBalance=Math.max(g.clicks,num(s.bestBalance));
 for(const [k] of reg)g.regular[k]=Math.floor(num(s.regular?.[k]));
 for(const [k,,, ,max] of perm)g.permanent[k]=Math.min(max,Math.floor(num(s.permanent?.[k])));
 for(const [k] of arenaUp)g.arenaUpgrades[k]=Math.min(1200,Math.floor(num(s.arenaUpgrades?.[k])));
 for(const [k] of pot)g.potions[k]=num(s.potions?.[k]);
 for(const [k] of ach)if(s.achievements?.[k]===true)g.achievements[k]=true;
 const seen=new Set();
 for(const p of Array.isArray(s.pets)?s.pets:[]){
 if(!p||typeof p.id!=="string"||seen.has(p.id)||typeof p.name!=="string"||!Array.isArray(p.bonuses)||p.bonuses.length!==2||!p.bonuses.every(b=>b&&types.includes(b.type)&&Number.isFinite(b.value)&&b.value>=0))continue;
 seen.add(p.id);g.pets.push({...p,rarity:String(p.rarity||"common").toLowerCase(),fusionTier:Math.floor(num(p.fusionTier))});
 }
 g.equipped=[...new Set(Array.isArray(s.equipped)?s.equipped:[])].filter(k=>seen.has(k)).slice(0,3+g.permanent.slots);
 const discovered=new Set([...(Array.isArray(s.hatched)?s.hatched:[]),...g.pets.map(p=>p.eggName)]);
 g.hatched=eggs.map(e=>e.name).filter(n=>discovered.has(n));
 g.arcadeUnlocked=s.arcadeUnlocked===true;g.orbitUnlocked=s.orbitUnlocked===true;
 g.speedUpgrades=Math.min(20,Math.floor(num(s.speedUpgrades)));g.ringUpgrades=Math.min(9,Math.floor(num(s.ringUpgrades)));
 g.orbitPhase=num(s.orbitPhase)%1;return g
}
let g=restore(read(SAVE)),dirty=false,revision=0;
let db=null,user=null,ready=false,epoch=0,uploaded=0,busy=false,knownBest=0,authBusy=false;
const changed=()=>{dirty=true;revision++};
function localSave(){if(dirty&&put(SAVE,g))dirty=false}
const active=k=>g.potions[k]>Date.now(),mult=()=>active("clicks")?1.25:1,slots=()=>3+g.permanent.slots;
function unlockAchievements(){let any=false;for(const [k,,,,,,test] of ach)if(!g.achievements[k]&&test(g)){g.achievements[k]=true;any=true}if(any){changed();drawAchievements()}}
function earn(n){if(!(n>0)||!Number.isFinite(n))return;g.clicks+=n;g.runEarned+=n;g.lifetimeClicks+=n;g.bestBalance=Math.max(g.bestBalance,g.clicks);changed();unlockAchievements()}
function powers(){let kp=0,flat=0,ip=0,idle=g.permanent.legacy;
 for(const [k,,,,rate] of reg)idle+=g.regular[k]*rate;
 for(const [k,,,a,b,c] of ach)if(g.achievements[k]){kp+=a;ip+=b;idle+=c}
 for(const p of g.pets)if(g.equipped.includes(p.id))for(const b of p.bonuses){if(b.type==="keyPercent")kp+=b.value;else if(b.type==="keyFlat")flat+=b.value;else ip+=b.value}
 return [(admin.keyClicks??((1+g.regular.clickPower)*(1+.25*g.rebirthCount)*(1+kp)+flat))*mult(),(admin.clicksPerSecond??(idle*(1+ip)))*mult()]
}
const reward=()=>Math.floor(Math.sqrt(g.runEarned/10000))*(active("rebirth")?2:1);
const duration=()=>Math.max(.25,8*.8**g.speedUpgrades);
const ringPay=()=>25000*(1+g.ringUpgrades);
const speedCost=()=>Math.ceil(1e5*1.65**g.speedUpgrades),ringCost=()=>Math.ceil(25e4*2.1**g.ringUpgrades);
const ballCount=()=>admin.ballCount??(1+g.arenaUpgrades.balls),bounce=()=>admin.bounceClicks??(500+250*g.arenaUpgrades.bounce);
function priceButton(title,cost,fn){const b=btn(title,()=>{if(g.clicks>=cost)fn()});b.dataset.cost=cost;return b}
function spend(cost,fn){if(!Number.isFinite(cost)||g.clicks<cost)return;g.clicks-=cost;fn();commit()}
function commit(){changed();unlockAchievements();render();localSave()}
function economy(){
 const [key,idle]=powers();$("balance").textContent=fmt(g.clicks);
 $("stats").replaceChildren(...[`${fmt(key)} clicks/key`,`${fmt(idle)} idle/sec`,`${fmt(g.keysPressed)} keys pressed`,`${fmt(g.rebirthPoints)} RP`].map(t=>node("span",t)));
 $("progress").textContent=`Run earnings: ${fmt(g.runEarned)} · Reward: ${fmt(reward())} RP`;$("rebirth").disabled=reward()<1;
 for(const b of document.querySelectorAll("[data-cost]"))b.disabled=g.clicks<Number(b.dataset.cost);
 $("unlockArena").disabled=g.clicks<25000;$("unlockOrbit").disabled=g.clicks<1e7;
 $("speedUpgrade").disabled=g.speedUpgrades>=20||g.clicks<speedCost();$("ringUpgrade").disabled=g.ringUpgrades>=9||g.clicks<ringCost();
}
function odds(e){const luck=(1+.1*g.permanent.fortune)*(active("luck")?1.5:1),w=e.odds.map((n,i)=>n*luck**i);return [w,w.reduce((a,b)=>a+b,0),Math.min(.05,(.001+.0005*g.permanent.secretSeeker)*(active("luck")?1.5:1))]}
function drawEggs(){const root=$("eggs");root.replaceChildren();for(const e of eggs){const a=node("article",null,"egg"),d=node("details"),ul=node("ul"),[w,sum,secret]=odds(e);
 d.append(node("summary","Current pet odds"));e.names.forEach((n,i)=>ul.append(node("li",`${e.icons[i]} ${n} · ${fmt(100*(i===6?secret:(1-secret)*w[i]/sum))}%`,rarity[i])));d.append(ul);
 a.append(node("h3",`${e.icon} ${e.name}`),node("small",`Tier ${e.tier}`),d,priceButton(`Hatch · ${fmt(e.cost)}`,e.cost,()=>hatch(e)));root.append(a)}}
const bonusText=b=>b.type==="keyFlat"?`+${fmt(b.value)} clicks/key`:`+${fmt(100*b.value)}% ${b.type==="keyPercent"?"key":"idle"} clicks`;
const petName=p=>`${p.icon||"🐾"} ${p.name}${p.fusionTier?" · Fusion "+p.fusionTier:""}`;
let revealTimer=0;
function result(title,icon,text){$("art").className="";$("art").textContent=icon;$("resultTitle").textContent=title;$("resultText").textContent=text;$("continue").hidden=false;if(!$("result").open)$("result").showModal()}
function hatch(e){if(g.clicks<e.cost||$("result").open)return;
 const [w,sum,secret]=odds(e);let i=6;if(Math.random()>=secret){let r=Math.random()*sum;i=0;while(i<5&&r>=w[i])r-=w[i++]}
 const pool=[0,1,2],bonuses=Array.from({length:2},()=>{const j=pool.splice(Math.floor(Math.random()*pool.length),1)[0],[lo,hi]=ranges[i][j];return {type:types[j],value:(lo+Math.random()*(hi-lo))*e.tier}});
 const p={id:id(),name:e.names[i],icon:e.icons[i],rarity:rarity[i],eggName:e.name,fusionTier:0,bonuses};
 spend(e.cost,()=>{g.pets.push(p);if(g.equipped.length<slots())g.equipped.push(p.id);if(!g.hatched.includes(e.name))g.hatched.push(e.name)});
 const reveal=()=>{result(i===6?"Secret pet discovered!":"Egg hatched!",p.icon,`${p.rarity} ${p.name} — ${bonuses.map(bonusText).join(" · ")}`);if(i>=3&&cfg.eggAnimations){$("result").classList.add("glow");$("result").style.setProperty("--glow",["#d9a8ff","#ffca75","#ff9bbe","#ffe27a"][i-3])}};
 if(!cfg.eggAnimations||matchMedia("(prefers-reduced-motion: reduce)").matches){reveal();return}
 result("Your egg is hatching…",e.icon,e.name);$("art").className="wiggle";$("continue").hidden=true;revealTimer=setTimeout(reveal,1100)
}
$("result").addEventListener("close",()=>{clearTimeout(revealTimer);$("result").classList.remove("glow")});
function drawPets(){
 const eq=$("equipped"),col=$("collection"),fus=$("fusion");for(const r of [eq,col,fus])r.replaceChildren();
 $("eqTitle").textContent=`Equipped Pets (${g.equipped.length}/${slots()})`;$("petTitle").textContent=`Pet Collection (${g.pets.length})`;$("best").disabled=!g.pets.length;
 const groups=new Map();
 for(const p of g.pets){const equipped=g.equipped.includes(p.id),desc=`${p.rarity} · ${p.bonuses.map(bonusText).join(" · ")}`;
 const toggle=()=>{if(g.equipped.includes(p.id))g.equipped=g.equipped.filter(k=>k!==p.id);else if(g.equipped.length<slots())g.equipped.push(p.id);commit()};
 const b=btn(equipped?"Unequip":"Equip",toggle);b.disabled=!equipped&&g.equipped.length>=slots();row(col,petName(p),desc,b,p.rarity);
 if(equipped)row(eq,petName(p),desc,btn("Unequip",toggle),p.rarity);
 else{const k=JSON.stringify([p.name,p.rarity,p.fusionTier]);if(!groups.has(k))groups.set(k,[]);groups.get(k).push(p)}}
 for(const group of groups.values()){const first=group[0],b=btn("Fuse three",()=>{if(group.length<3||!confirm(`Fuse three ${first.name} pets? This cannot be undone.`))return;
 const parents=group.slice(0,3),p={...first,id:id(),fusionTier:first.fusionTier+1,bonuses:first.bonuses.map(b=>({type:b.type,value:1.5*Math.max(...parents.flatMap(x=>x.bonuses.filter(y=>y.type===b.type).map(y=>y.value)))}))};
 g.pets=g.pets.filter(x=>!parents.includes(x));g.pets.push(p);commit();result("Fusion complete!",p.icon,petName(p)+" — "+p.bonuses.map(bonusText).join(" · "))});
 b.disabled=group.length<3;row(fus,petName(first),`${group.length} unequipped · 3 required`,b)}
 if(!eq.children.length)eq.append(node("p","No pets equipped."));if(!col.children.length)col.append(node("p","Hatch an egg to start your collection."));if(!fus.children.length)fus.append(node("p","Unequipped pets appear here."))
}
function drawShops(){for(const k of ["regular","permanent","arenaShop","potions"])$(k).replaceChildren();
 for(const [k,n,base,growth,rate] of reg){const lv=g.regular[k],c=Math.ceil(base*growth**lv*(1-.05*g.permanent.market));row($("regular"),`${n} · ${lv} owned`,rate?`+${rate} idle clicks/sec`:"+1 base click/key",priceButton(`Buy · ${fmt(c)}`,c,()=>spend(c,()=>g.regular[k]++)))}
 for(const [k,n,base,step,max,desc] of perm){const lv=g.permanent[k],c=base+step*lv,b=btn(lv===max?"Max level":`Buy · ${c} RP`,()=>{if(g.permanent[k]>=max||g.rebirthPoints<c)return;g.rebirthPoints-=c;g.permanent[k]++;commit()});b.disabled=lv>=max||g.rebirthPoints<c;row($("permanent"),`${n} · ${lv}/${max}`,desc,b)}
 for(const [k,n,base,desc] of arenaUp){const lv=g.arenaUpgrades[k],c=Math.ceil(base*1.8**lv);row($("arenaShop"),`${n} · Level ${lv}`,desc,priceButton(`Buy · ${fmt(c)}`,c,()=>spend(c,()=>g.arenaUpgrades[k]++)))}
 for(const [k,n,desc] of pot){const a=node("article"),t=node("p"),b=priceButton("Buy · 2,500",2500,()=>spend(2500,()=>g.potions[k]=Date.now()+150000));t.id="timer-"+k;b.id="buy-"+k;a.append(node("h3",n),node("p",desc),t,b);$("potions").append(a)}
 potionTimers();$("arenaInfo").textContent=`${ballCount()} balls · ${fmt(bounce())} base clicks per bounce.`;
}
function potionTimers(){for(const [k] of pot){const s=Math.max(0,Math.ceil((g.potions[k]-Date.now())/1000));$("timer-"+k).textContent=s?`Active · ${s}s remaining`:"Inactive";$("buy-"+k).textContent=(s?"Refresh":"Buy")+" · 2,500"}}
function drawAchievements(){const a=$("achievements");a.replaceChildren();let count=0;for(const [k,n,d,key,idle,flat] of ach){const done=g.achievements[k];if(done)count++;const r=node("article",null,done?"done":"");r.append(node("h3",(done?"✅ ":"🔒 ")+n),node("p",d),node("small",[key&&`+${fmt(key*100)}% key`,idle&&`+${fmt(idle*100)}% idle`,flat&&`+${flat} idle/sec`].filter(Boolean).join(" · ")));a.append(r)}$("achProgress").textContent=`${count}/${ach.length} completed · Bonuses survive rebirth.`}
function orbitVisual(){const full=g.speedUpgrades===20;$("orbitCore").textContent=full?"Full ring":Math.floor(100*g.orbitPhase)+"%";
 if(!full&&!matchMedia("(prefers-reduced-motion: reduce)").matches)for(const r of $("orbitDisplay").querySelectorAll(".ring"))r.style.transform=`rotate(${360*g.orbitPhase+Number(r.dataset.offset)}deg)`}
function drawOrbit(){const full=g.speedUpgrades===20,rings=1+g.ringUpgrades;$("unlockOrbit").hidden=g.orbitUnlocked;$("orbitPanel").hidden=!g.orbitUnlocked;
 if(!g.orbitUnlocked)return;const d=$("orbitDisplay");d.querySelectorAll(".ring").forEach(r=>r.remove());d.classList.toggle("full",full);
 for(let i=0;i<rings;i++){const r=node("span",null,"ring");r.style.inset=(3+i*3.5)+"%";r.dataset.offset=i*29;d.append(r)}
 $("orbitInfo").textContent=`${rings} ring${rings===1?"":"s"} · ${fmt(ringPay()*mult())} clicks ${full?"per second":`every ${fmt(duration())} seconds`}`;
 $("speedUpgrade").textContent=full?"Speed · MAX":`Speed ${g.speedUpgrades}/20 · ${fmt(speedCost())} clicks`;
 $("ringUpgrade").textContent=rings===10?"Rings · MAX":`Add ring · ${fmt(ringCost())} clicks`;orbitVisual()}
function render(){drawEggs();drawPets();drawShops();drawOrbit();drawAchievements();$("unlockArena").hidden=g.arcadeUnlocked;$("arenaPanel").hidden=!g.arcadeUnlocked;economy()}
function tap(){const n=powers()[0];g.keysPressed++;changed();earn(n);$("last").textContent=`Earned ${fmt(n)} clicks.`;economy()}
on("tap",tap);document.addEventListener("keydown",e=>{if(e.repeat||e.isComposing||e.ctrlKey||e.altKey||e.metaKey||document.querySelector("dialog[open]")||e.target.closest?.("input,textarea,select,[contenteditable=true]"))return;
 if(e.key.length!==1||e.key===" "&&e.target.closest?.("button,a,summary"))return;if(e.key===" ")e.preventDefault();tap()});
on("best",()=>{const score=p=>p.bonuses.reduce((s,b)=>s+(b.type==="keyFlat"?b.value/(1+.25*g.rebirthCount):b.value),0);g.equipped=[...g.pets].sort((a,b)=>score(b)-score(a)).slice(0,slots()).map(p=>p.id);commit()});
for(const [tab,permanent] of [["regTab",false],["permTab",true]])on(tab,()=>{$("regular").hidden=permanent;$("permanent").hidden=!permanent;$("regTab").setAttribute("aria-pressed",String(!permanent));$("permTab").setAttribute("aria-pressed",String(permanent))});
on("rebirth",()=>{const n=reward();if(!n)return;g.rebirthPoints+=n;g.rebirthCount++;g.clicks=g.runEarned=0;for(const [k] of reg)g.regular[k]=0;commit();$("last").textContent=`Rebirth complete! Earned ${fmt(n)} RP.`});
on("unlockArena",()=>{if(!g.arcadeUnlocked)spend(25000,()=>g.arcadeUnlocked=true)});
on("unlockOrbit",()=>{if(!g.orbitUnlocked)spend(1e7,()=>g.orbitUnlocked=true)});
on("speedUpgrade",()=>{if(g.orbitUnlocked&&g.speedUpgrades<20)spend(speedCost(),()=>g.speedUpgrades++)});
on("ringUpgrade",()=>{if(g.orbitUnlocked&&g.ringUpgrades<9)spend(ringCost(),()=>g.ringUpgrades++)});
for(const b of document.querySelectorAll("[data-close]"))b.onclick=()=>$(b.dataset.close).close();
on("settingsButton",()=>$("settings").showModal());
function volumes(){for(const [k,input,label] of [["sfx","sfx","sfxPct"],["master","master","masterPct"],["music","musicVol","musicPct"]]){$(input).value=cfg[k];$(label).textContent=Math.round(100*cfg[k])+"%"}$("music").volume=cfg.music*cfg.master;$("animations").textContent="Hatch animations: "+(cfg.eggAnimations?"On":"Off");$("animations").setAttribute("aria-pressed",String(cfg.eggAnimations))}
for(const [k,i] of [["sfx","sfx"],["master","master"],["music","musicVol"]])$(i).oninput=()=>{cfg[k]=Number($(i).value);put(SET,cfg);volumes()};
on("animations",()=>{cfg.eggAnimations=!cfg.eggAnimations;put(SET,cfg);volumes()});
on("reset",()=>{if(confirm("Reset only your current click balance to zero?")){g.clicks=0;commit();$("last").textContent="Click balance reset. Upgrades and run earnings kept."}});
on("safeButton",()=>{$("code").value="";$("safeMsg").textContent="";$("safe").showModal()});
$("gate").onsubmit=e=>{e.preventDefault();if($("code").value!=="1931"){$("safeMsg").textContent="Incorrect code.";return}$("gate").hidden=true;$("adjust").hidden=false};
on("lock",()=>{$("gate").hidden=false;$("adjust").hidden=true;$("code").value=""});
for(const [k,name,lo,hi,step] of adminDefs){const l=node("label",name),i=node("input");i.type="number";i.min=lo;i.max=hi;i.step=step;i.value=admin[k]??"";i.placeholder="Normal game value";l.append(i);$("adminFields").append(l);
 i.onchange=()=>{const v=i.valueAsNumber;admin[k]=Number.isFinite(v)?clamp(step===1?Math.floor(v):v,lo,hi):k==="ballSpeed"?1:null;i.value=admin[k]??"";put(ADM,admin);render()}}
const audio=$("music"),tracks=[];let selected=-1,playToken=0;
function playlist(){const root=$("playlist");root.replaceChildren();tracks.forEach((t,i)=>{const r=node("div",null,"row"),b=btn((selected===i?"▶ ":"")+t.name,()=>select(i,true));if(selected===i)b.className="current";
 r.append(b,btn("Remove",()=>{const was=!audio.paused,old=tracks.splice(i,1)[0];if(i===selected)select(tracks.length?Math.min(i,tracks.length-1):-1,was);else if(i<selected)selected--;URL.revokeObjectURL(old.url);playlist()}));root.append(r)});
 $("trackName").textContent=tracks[selected]?"Selected: "+tracks[selected].name:"Add music to start a playlist.";$("play").textContent=audio.paused?"Play":"Pause";for(const k of ["prev","next","play"])$(k).disabled=!tracks.length}
async function select(i,play){const token=++playToken;audio.pause();selected=i;if(i<0){audio.removeAttribute("src");audio.load();playlist();return}audio.src=tracks[i].url;playlist();if(play)try{await audio.play()}catch{if(token===playToken)$("trackName").textContent="Playback did not start. Try Play or choose another file."}}
$("files").onchange=e=>{for(const f of e.target.files)tracks.push({name:f.name,url:URL.createObjectURL(f)});e.target.value="";if(selected<0&&tracks.length)select(0,true);else playlist()};
on("play",async()=>{if(audio.paused){try{await audio.play()}catch{$("trackName").textContent="Could not play this file."}}else audio.pause()});
for(const [k,dir] of [["prev",-1],["next",1]])on(k,()=>select((selected+dir+tracks.length)%tracks.length,true));
audio.onended=()=>{if(tracks.length)select((selected+1)%tracks.length,true)};audio.onplay=audio.onpause=()=>{$("play").textContent=audio.paused?"Play":"Pause"};
let balls=[],lastFrame=performance.now(),lastSound=0,ac=null;
document.addEventListener("pointerdown",()=>{try{const A=window.AudioContext||window.webkitAudioContext;if(!A)return;ac??=new A();if(ac.state==="suspended")ac.resume().catch(()=>{})}catch{}},{passive:true});
function dink(now){if(!ac||ac.state!=="running"||now-lastSound<80||!cfg.master||!cfg.sfx)return;lastSound=now;const o=ac.createOscillator(),v=ac.createGain();o.frequency.value=880;v.gain.setValueAtTime(.025*cfg.master*cfg.sfx,ac.currentTime);v.gain.exponentialRampToValueAtTime(.00001,ac.currentTime+.07);o.connect(v);v.connect(ac.destination);o.start();o.stop(ac.currentTime+.075);o.onended=()=>{o.disconnect();v.disconnect()}}
const ctx=$("arena").getContext("2d");
function frame(now){const dt=Math.min(.05,(now-lastFrame)/1000);lastFrame=now;
 if(g.arcadeUnlocked&&ctx){const n=ballCount();while(balls.length<n){const a=Math.random()*Math.PI*2;balls.push({x:150+60*Math.random(),y:150+60*Math.random(),dx:Math.cos(a),dy:Math.sin(a)})}balls.length=n;
 const travel=Math.min(140,Math.hypot(2.1,1.5)*60*admin.ballSpeed*1.1**g.arenaUpgrades.speed*dt);let hits=0;
 ctx.clearRect(0,0,360,360);ctx.beginPath();ctx.arc(180,180,166,0,Math.PI*2);ctx.strokeStyle="#7884c4";ctx.stroke();
 balls.forEach((b,i)=>{b.x+=b.dx*travel;b.y+=b.dy*travel;const x=b.x-180,y=b.y-180,d=Math.hypot(x,y);
 if(d>=155){const nx=x/d,ny=y/d,dot=b.dx*nx+b.dy*ny;if(dot>0){b.dx-=2*dot*nx;b.dy-=2*dot*ny;hits++}b.x=180+154.9*nx;b.y=180+154.9*ny}
 ctx.beginPath();ctx.arc(b.x,b.y,11,0,Math.PI*2);ctx.fillStyle=["#ff7b91","#ffd166","#76e7c4","#79aaff","#d59aff","#ff9c62"][i%6];ctx.fill()});if(hits){earn(hits*bounce()*mult());dink(now)}
 }requestAnimationFrame(frame)}
let lastTick=performance.now(),lastLuck=active("luck"),lastBoost=active("clicks");
function tick(){const now=performance.now(),dt=Math.min(1,(now-lastTick)/1000);lastTick=now;
 let income=powers()[1]*dt;if(g.orbitUnlocked){if(g.speedUpgrades===20)income+=ringPay()*dt*mult();else{g.orbitPhase+=dt/duration();const rev=Math.floor(g.orbitPhase);g.orbitPhase-=rev;income+=rev*ringPay()*mult();orbitVisual()}}
 earn(income);if(active("luck")!==lastLuck){lastLuck=active("luck");drawEggs()}if(active("clicks")!==lastBoost){lastBoost=active("clicks");drawOrbit()}economy()}
let boardRequest=0;
async function leaderboard(){const seq=++boardRequest;const lists=[$("leaderboardList"),$("microList")];try{if(!db)throw Error();const {data,error}=await db.from("game_profiles").select("username,score").order("score",{ascending:false}).limit(10);if(error)throw error;if(seq!==boardRequest)return;
 lists.forEach((list,j)=>{list.replaceChildren();for(const [i,r] of data.slice(0,j?5:10).entries()){const li=node("li");li.append(node("span",`${i+1}. ${r.username}`),node("span",fmt(Number(r.score)||0)));list.append(li)}if(!data.length)list.append(node("li","No scores yet."))})
 }catch{if(seq===boardRequest)for(const list of lists)list.replaceChildren(node("li","Leaderboard unavailable."))}}
on("reloadScores",leaderboard);
function authUI(){$("authForm").hidden=!!user;$("signout").hidden=!user;$("signin").disabled=$("signup").disabled=!db||authBusy}
async function session(s){const u=s?.user||null;if(u&&user?.id===u.id)return;
 const token=++epoch;ready=false;user=u;knownBest=0;authUI();
 if(!u){$("authStatus").textContent="Signed out. Progress saves in this browser.";return}
 $("authStatus").textContent="Loading account progress…";
 try{const [p,v]=await Promise.all([db.from("game_profiles").select("username,score").eq("id",u.id).maybeSingle(),db.from("game_saves").select("save_data").eq("user_id",u.id).maybeSingle()]);
 if(token!==epoch)return;if(p.error||v.error||!p.data)throw Error("Could not load the profile or cloud save.");
 if(v.data?.save_data){g=restore(v.data.save_data);balls=[];lastTick=performance.now();if($("result").open)$("result").close()}
 knownBest=Number(p.data.score)||0;ready=true;commit();uploaded=v.data?.save_data?revision:revision-1;
 $("authStatus").textContent=`Signed in as ${p.data.username}.`;$("saveStatus").textContent=v.data?.save_data?"Account progress loaded.":"Browser progress queued for cloud save."
 }catch(e){if(token===epoch)$("authStatus").textContent=e.message+" Cloud writes paused; sign out and back in to retry."}}
async function sync(){if(!ready||!user||busy||uploaded===revision)return;busy=true;const token=epoch,uid=user.id,rev=revision,snapshot=JSON.parse(JSON.stringify(g));
 try{const r=await db.from("game_saves").upsert({user_id:uid,save_data:snapshot},{onConflict:"user_id"});if(r.error)throw r.error;if(epoch!==token)return;
 const score=Math.floor(snapshot.bestBalance);if(score>knownBest){const q=await db.from("game_profiles").update({score}).eq("id",uid).lt("score",score);if(q.error)throw q.error;if(epoch!==token)return;knownBest=score;leaderboard()}
 uploaded=rev;$("saveStatus").textContent="Progress synced to your account."
 }catch{if(token===epoch)$("saveStatus").textContent="Cloud sync failed; retrying while this game is open."}finally{busy=false}}
async function authenticate(signup){if(authBusy||!db||!$("authForm").reportValidity())return;const email=$("email").value.trim(),password=$("password").value,username=$("username").value.trim();
 if(signup&&!/^[A-Za-z0-9_]{3,20}$/.test(username)){$("authStatus").textContent="Choose a 3–20 character username using letters, numbers, or underscores.";return}
 authBusy=true;authUI();try{const options={data:{username}};if(/^https?:$/.test(location.protocol))options.emailRedirectTo=location.origin+location.pathname;
 const r=signup?await db.auth.signUp({email,password,options}):await db.auth.signInWithPassword({email,password});if(r.error)throw r.error;$("password").value="";
 if(r.data.session)await session(r.data.session);else $("authStatus").textContent="Check your email to confirm your account, then sign in."
 }catch(e){$("authStatus").textContent=e.message}finally{authBusy=false;authUI()}}
$("authForm").onsubmit=e=>{e.preventDefault();authenticate(false)};on("signup",()=>authenticate(true));
on("signout",async()=>{if(!db)return;$("signout").disabled=true;try{localSave();while(busy)await new Promise(r=>setTimeout(r,50));await sync();if(ready&&revision!==uploaded&&!confirm("Some progress has not synced. Sign out and keep the browser copy?"))return;const r=await db.auth.signOut();if(r.error)throw r.error;await session(null)}catch(e){$("authStatus").textContent=e.message}finally{$("signout").disabled=false}});
async function connect(){try{db=window.supabase.createClient("https://eamsvfphqnsnziucifoo.supabase.co","sb_publishable_ICcx9RHzbbI9UOdx1fswkQ_u7m6xcwg");authUI();
 db.auth.onAuthStateChange((_e,s)=>{setTimeout(()=>session(s),0)});leaderboard()
 }catch{offline()}}
function offline(){$("authStatus").textContent="Online services unavailable. You can still play and save locally.";leaderboard()}
unlockAchievements();render();volumes();playlist();localSave();requestAnimationFrame(frame);
setInterval(tick,100);setInterval(()=>{potionTimers();localSave()},1000);setInterval(sync,5000);
window.addEventListener("pagehide",localSave);document.addEventListener("visibilitychange",()=>{if(document.hidden){localSave();sync()}});
const sdk=document.createElement("script");sdk.src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2";sdk.onload=connect;sdk.onerror=offline;document.head.append(sdk);
</script>
</body>
</html>
