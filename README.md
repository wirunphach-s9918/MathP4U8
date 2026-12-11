<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>สถานีมุมมหัศจรรย์ – เกมคณิตศาสตร์ ป.4 เรื่อง มุม</title>
<meta name="claude:search" content="เกมคณิตศาสตร์สำหรับนักเรียนชั้น ป.4 เรื่อง มุม ฝึกเรียกชื่อมุม ชนิดของมุม วัดมุมด้วยโพรแทรกเตอร์ และสร้างมุม ธีมสถานีรถไฟเวทมนตร์ยามค่ำคืน มี 3 ชานชาลา ข้อละ 5 คำถาม เล่นบนมือถือหรือคอมพิวเตอร์ได้ คล้ายเกมผจญภัยโรงเรียนพ่อมด">
<meta name="author" content="ครูวิรัลพัชษ์ สว่างเดือน">
<link href="https://fonts.googleapis.com/css2?family=Mali:wght@600;700&family=Sarabun:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#0d1033;--card:#232a6b;--card2:#2f3890;--ink:#f6f3ff;--muted:#b9b8e6;--gold:#ffd166;--ok:#4fe3a1;--bad:#ff7b8f;--blue:#6aa6ff;--teal:#5eead4;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px);background:var(--bg)}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;font-family:'Sarabun',system-ui,sans-serif;font-size:18px;line-height:1.5;color:var(--ink);background:radial-gradient(900px 500px at 50% -5%,#41349b,transparent 65%),linear-gradient(#0d1033,#171a4a 60%,#2a1c47);background-color:var(--bg);min-height:100%}
#sky{position:fixed;inset:0;pointer-events:none;background-image:radial-gradient(1.5px 1.5px at 20px 30px,#fff,transparent),radial-gradient(1.5px 1.5px at 90px 120px,#ffe9a8,transparent),radial-gradient(1px 1px at 150px 60px,#fff,transparent),radial-gradient(1.5px 1.5px at 60px 170px,#cfd8ff,transparent);background-size:180px 200px;opacity:.7;animation:tw 4s ease-in-out infinite alternate}
@keyframes tw{to{opacity:.35}}
.app{position:relative;max-width:720px;margin:0 auto;padding:14px 14px 40px}
.top{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:12px}
.brand{font-family:'Mali','Sarabun',sans-serif;font-weight:700;font-size:20px;color:var(--gold);cursor:pointer}
.pill{background:var(--card);border:1px solid #4a54b8;border-radius:99px;padding:4px 14px;font-weight:700}
.card{background:linear-gradient(160deg,var(--card),#1b2058);border:1px solid #3f49a8;border-radius:20px;padding:18px;box-shadow:0 10px 30px rgba(0,0,0,.35)}
h1,h2{font-family:'Mali','Sarabun',sans-serif;margin:.2em 0}
h1{font-size:28px;color:var(--gold)}
h2{font-size:22px}
.sign{display:inline-block;background:#12154a;border:3px solid var(--gold);border-radius:10px;padding:2px 18px;font-family:'Mali',sans-serif;font-weight:700;font-size:22px;color:var(--gold);box-shadow:0 0 18px rgba(255,209,102,.45)}
.owl{display:flex;gap:12px;align-items:flex-start;margin:14px 0}
.owl .e{font-size:44px;line-height:1}
.bubble{background:#12154a;border-radius:14px;padding:10px 14px;border:1px solid #3f49a8}
.stations{display:grid;gap:12px;margin-top:10px}
.st{display:flex;align-items:center;gap:14px;width:100%;text-align:left;font:inherit;color:inherit;background:var(--card2);border:2px solid #5560d4;border-radius:16px;padding:14px;cursor:pointer;min-height:68px}
.st:hover,.st:focus-visible{border-color:var(--gold);outline:none}
.st .ic{font-size:34px}
.st b{display:block;font-family:'Mali',sans-serif;font-size:19px}
.st small{color:var(--muted);font-size:15px}
.st .stars{margin-left:auto;white-space:nowrap;font-size:20px}
.note{color:var(--muted);font-size:14px;margin-top:14px}
.track{position:relative;height:38px;margin:4px 0 12px}
.track .rail{position:absolute;left:0;right:0;top:25px;height:6px;border-radius:3px;background:repeating-linear-gradient(90deg,#6b5a3a 0 8px,#3b3020 8px 12px)}
.track .dot{position:absolute;top:21px;width:14px;height:14px;border-radius:50%;background:#3b3a7a;border:2px solid #8f93e8}
.track .dot.on{background:var(--gold);border-color:#fff}
.train{position:absolute;top:0;font-size:28px;transition:left .6s ease}
.meta{display:flex;justify-content:space-between;color:var(--muted);font-size:15px}
.q{font-size:20px;font-weight:700;margin:6px 0 10px}
.fig{background:#0f1241;border:1px solid #3f49a8;border-radius:16px;padding:8px;text-align:center}
.fig svg{width:100%;max-width:420px;height:auto;display:block;margin:0 auto}
.opts{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px}
.opt,.btn{font:inherit;font-weight:700;color:var(--ink);background:var(--card2);border:2px solid #5560d4;border-radius:14px;padding:12px;min-height:52px;cursor:pointer}
.opt:hover:not(:disabled){border-color:var(--gold)}
.opt.ok{background:#12724f;border-color:var(--ok)}
.opt.bad{background:#7a2a3d;border-color:var(--bad)}
.opt:disabled{cursor:default}
.btn{background:linear-gradient(#ffd166,#f4a93c);color:#2a1a00;border-color:#fff3c4;padding:12px 22px}
.btn.alt{background:var(--card2);color:var(--ink);border-color:#5560d4}
.fb{margin-top:14px;border-radius:14px;padding:12px 14px;animation:pop .35s ease}
.fb.good{background:rgba(79,227,161,.16);border:1px solid var(--ok)}
.fb.bad{background:rgba(255,123,143,.16);border:1px solid var(--bad)}
.fb p{margin:.3em 0 .8em}
@keyframes pop{from{transform:scale(.94);opacity:0}}
.ctrl{display:flex;align-items:center;gap:12px;margin-top:12px}
.ctrl input{flex:1;height:36px;accent-color:#ffd166}
.read{font-family:'Mali',sans-serif;font-size:26px;font-weight:700;color:var(--gold);min-width:78px;text-align:center}
.proto{touch-action:none;cursor:grab}
.row{display:flex;gap:10px;flex-wrap:wrap;margin-top:14px}
.big{font-size:56px;text-align:center}
.intro{position:relative;overflow:hidden;border-radius:22px;border:1px solid #3f49a8;min-height:560px;background:linear-gradient(#0b0d36,#1f1b5c 68%,#3b2a6e);padding:20px 14px 110px;text-align:center;box-shadow:0 10px 30px rgba(0,0,0,.4)}
.moon{position:absolute;top:16px;right:20px;width:56px;height:56px;border-radius:50%;background:radial-gradient(circle at 35% 35%,#fffbe0,#ffe58a 60%,#e8c25a);box-shadow:0 0 40px 10px rgba(255,229,138,.45);animation:glow 4s ease-in-out infinite alternate}
@keyframes glow{to{box-shadow:0 0 60px 18px rgba(255,229,138,.6)}}
.castle{position:absolute;left:0;right:0;bottom:46px;width:100%;height:auto}
.win{fill:#ffd166;animation:tw 2.4s ease-in-out infinite alternate}
.owlfly{position:absolute;font-size:34px;z-index:1;animation:fly 10s linear infinite}
@keyframes fly{0%{left:-70px;top:90px}50%{top:50px}100%{left:105%;top:110px}}
.ibox{position:relative;z-index:2}
.ititle{font-size:34px;margin:.15em 0 0;text-shadow:0 0 18px rgba(255,209,102,.6);animation:rise 1s ease both}
.sub{color:var(--muted);font-size:15px;animation:rise 1s .3s ease both}
.letter{background:#f4e7c1;color:#3a2a10;border-radius:10px;padding:12px 16px;margin:16px auto;max-width:440px;font-family:'Mali',sans-serif;font-size:16px;text-align:left;box-shadow:0 6px 20px rgba(0,0,0,.5);transform:rotate(-1.5deg);border:2px solid #c9a24b}
.letter span{display:block;opacity:0;animation:rise .8s ease forwards}
@keyframes rise{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
.nmi{font:inherit;text-align:center;border-radius:12px;border:2px solid #5560d4;background:#12154a;color:var(--ink);padding:10px;width:min(280px,86%);margin-bottom:12px}
.btn.go{font-size:20px;padding:14px 26px;animation:pulse 1.6s infinite}
@keyframes pulse{50%{box-shadow:0 0 0 12px rgba(255,209,102,.15),0 0 28px rgba(255,209,102,.8)}}
.rails{position:absolute;left:0;right:0;bottom:0;height:46px;background:linear-gradient(#1a1740,#0a0a22);border-top:4px solid #6b5a3a}
.rails::before{content:'';position:absolute;left:0;right:0;top:22px;height:6px;background:repeating-linear-gradient(90deg,#6b5a3a 0 8px,transparent 8px 14px)}
.trn{position:absolute;bottom:10px;font-size:34px;z-index:3;animation:chug 7s linear infinite}
@keyframes chug{from{left:-14%}to{left:108%}}
.trn i{position:absolute;left:-24px;top:-6px;font-size:18px;font-style:normal;animation:puff 1s linear infinite}
@keyframes puff{from{opacity:.9;transform:translateY(0) scale(.6)}to{opacity:0;transform:translate(-14px,-24px) scale(1.3)}}
.portal{position:fixed;inset:0;z-index:50;display:grid;place-items:center;background:#0d1033;text-align:center;font-family:'Mali',sans-serif;font-size:22px;color:var(--gold);padding:20px}
.portal.out{opacity:0;transition:opacity .6s}
.portal .ring{position:absolute;width:40px;height:40px;border-radius:50%;border:4px solid var(--gold);box-shadow:0 0 40px var(--gold);animation:ring 1.7s ease-in forwards}
@keyframes ring{to{transform:scale(40);opacity:.15}}
.portal .ptxt{position:relative;animation:rise .8s .2s both}
.owl .e{animation:fl 2.6s ease-in-out infinite}@keyframes fl{50%{transform:translateY(-5px) rotate(-4deg)}}
.sdots{display:flex;gap:7px;justify-content:center;margin:4px 0 8px}.sdot{width:10px;height:10px;border-radius:50%;background:#3b3a7a;transition:transform .3s}.sdot.on{background:var(--gold);transform:scale(1.4)}.sdot.dn{background:#8f93e8}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px;justify-content:center}.chip{background:#12154a;border:1px solid var(--gold);color:var(--gold);border-radius:99px;padding:3px 13px;font-size:15px;font-weight:600}
.hint{margin-top:8px;color:var(--teal);font-size:15px;text-align:center}
.tw{overflow-x:auto}.tb{width:100%;border-collapse:collapse;font-size:15px}.tb th,.tb td{padding:8px;border-bottom:1px solid #3f49a8;text-align:left;vertical-align:top}.tb th{color:var(--gold)}
@media (max-width:420px){.opts{grid-template-columns:1fr}h1{font-size:24px}}
#mute{position:fixed;right:14px;bottom:calc(14px + env(safe-area-inset-bottom,0px));z-index:60;width:48px;height:48px;border-radius:50%;border:2px solid #5560d4;background:var(--card);color:var(--ink);font-size:22px;cursor:pointer;box-shadow:0 4px 14px rgba(0,0,0,.45)}
.credit{margin-top:14px;font-family:'Mali',sans-serif;font-size:14px;color:var(--gold);opacity:.92;text-align:center}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div id="sky"></div>
<button id="mute" aria-label="เปิดหรือปิดเสียง" onclick="auToggle()">🔊</button>
<div class="app">
  <div class="top"><div class="brand" onclick="menu()">🚂 สถานีมุมมหัศจรรย์</div><div class="pill">✨ <span id="score">0</span> พลังเวท</div></div>
  <main id="main"></main>
</div>
<script>
const $=s=>document.querySelector(s);
const main=$('#main');
const ri=(a,b)=>Math.floor(Math.random()*(b-a+1))+a;
const shuffle=a=>{a=a.slice();for(let i=a.length-1;i>0;i--){const j=ri(0,i);[a[i],a[j]]=[a[j],a[i]]}return a};
const T={acute:['มุมแหลม','น้อยกว่า 90°'],right:['มุมฉาก','เท่ากับ 90°'],obtuse:['มุมป้าน','มากกว่า 90° แต่น้อยกว่า 180°'],straight:['มุมตรง','เท่ากับ 180°']};
const typeOf=d=>d<90?'acute':d==90?'right':d<180?'obtuse':'straight';
const stations=[
 {n:'สถานีทบทวน',t:'เรียนรู้และทบทวน: จุด เส้นตรง รังสี มุม',ic:'🔭'},
 {n:'ชานชาลา 1',t:'รู้จักมุมและชนิดของมุม',ic:'🪄'},
 {n:'ชานชาลา 2',t:'วัดมุมด้วยโพรแทรกเตอร์',ic:'📐'},
 {n:'ชานชาลา 3',t:'สร้างมุมด้วยเวทมนตร์',ic:'✨'}];
const state={name:'',score:0,stars:[0,0,0,0],cur:0,qi:0,qs:[],right:0,locked:false,tries:0};
const N=5;

/* ---------- audio (synthesized with Web Audio, no files) ---------- */
const AU={ctx:null,on:true,started:false,t:0,s:0,vol:.5};
const mtof=m=>440*Math.pow(2,(m-69)/12);
const CH=[[52,55,59,64],[48,52,55,60],[43,47,50,55],[50,54,57,62],[52,55,59,64],[48,52,55,60],[45,48,52,57],[47,51,54,57]];
const ARP=[0,1,2,3,2,1,2,3];
const MEL=[[76,0,74,76],[72,0,76,79],[79,0,78,79],[74,78,81,0],[83,0,81,79],[76,79,84,0],[81,0,79,76],[75,78,83,0]];
function auInit(){
  const C=window.AudioContext||window.webkitAudioContext;if(!C)return false;
  const c=AU.ctx=new C(),m=AU.master=c.createGain();m.gain.value=AU.vol;m.connect(c.destination);
  const d=c.createDelay(1),fb=c.createGain(),w=AU.wet=c.createGain();d.delayTime.value=.28;fb.gain.value=.32;w.gain.value=.4;
  w.connect(d);d.connect(fb);fb.connect(d);d.connect(m);
  const n=c.createBuffer(1,c.sampleRate,c.sampleRate),a=n.getChannelData(0);for(let i=0;i<a.length;i++)a[i]=Math.random()*2-1;AU.noise=n;
  return true}
function tone(f,t,d,type,v,wet=1){const c=AU.ctx,o=c.createOscillator(),g=c.createGain();o.type=type;o.frequency.value=f;g.gain.setValueAtTime(.0001,t);g.gain.linearRampToValueAtTime(v,t+.012);g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g);g.connect(AU.master);if(wet)g.connect(AU.wet);o.start(t);o.stop(t+d+.05)}
function hit(t,d,v,hp){const c=AU.ctx,s=c.createBufferSource(),f=c.createBiquadFilter(),g=c.createGain();s.buffer=AU.noise;f.type='highpass';f.frequency.value=hp;g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.0001,t+d);s.connect(f);f.connect(g);g.connect(AU.master);s.start(t);s.stop(t+d+.02)}
function kick(t){const c=AU.ctx,o=c.createOscillator(),g=c.createGain();o.frequency.setValueAtTime(140,t);o.frequency.exponentialRampToValueAtTime(42,t+.14);g.gain.setValueAtTime(.45,t);g.gain.exponentialRampToValueAtTime(.0001,t+.2);o.connect(g);g.connect(AU.master);o.start(t);o.stop(t+.25)}
function auStep(s,t){
  const bar=s>>3,i=s&7,ch=CH[bar];
  tone(mtof(ch[ARP[i]]+12),t,.45,'triangle',.07);
  const m=MEL[bar][i>>1];if(m&&i%2==0){tone(mtof(m),t,.75,'sine',.1);tone(mtof(m+12),t,.4,'sine',.025)}
  if(i==0||i==4){tone(mtof(ch[0]-12),t,.5,'triangle',.16,0);kick(t)}
  if(i==2||i==6)hit(t,.09,.06,1800);else hit(t,.03,.025,6000)}
function auTick(){const c=AU.ctx;while(AU.t<c.currentTime+.4){auStep(AU.s,AU.t);AU.t+=.19;AU.s=(AU.s+1)%64}}
function auStart(){
  if(!AU.on)return;
  if(AU.started){if(AU.ctx.state=='suspended')AU.ctx.resume();return}
  if(!auInit())return;AU.started=true;AU.ctx.resume();AU.t=AU.ctx.currentTime+.1;setInterval(auTick,100)}
function auVol(v){AU.vol=v;if(AU.master)AU.master.gain.setTargetAtTime(v,AU.ctx.currentTime,.3)}
function auToggle(){AU.on=!AU.on;$('#mute').textContent=AU.on?'🔊':'🔇';if(AU.on)auStart();else if(AU.ctx)AU.ctx.suspend()}
function sfx(k){
  if(!AU.on||!AU.ctx||AU.ctx.state=='closed')return;
  const t=AU.ctx.currentTime+.02;
  if(k=='ok')[72,76,79,84].forEach((m,i)=>tone(mtof(m),t+i*.07,.35,'triangle',.16));
  else if(k=='bad'){tone(mtof(60),t,.3,'sawtooth',.06);tone(mtof(55),t+.14,.4,'sawtooth',.06)}
  else if(k=='win')[72,76,79,84,88,91,96].forEach((m,i)=>{tone(mtof(m),t+i*.09,.6,'triangle',.14);tone(mtof(m-12),t+i*.09,.5,'sine',.08)});
  else if(k=='tap')tone(1200,t,.06,'square',.03,0);
  else if(k=='whistle'){tone(mtof(67),t,.7,'sawtooth',.06);tone(mtof(72),t,.7,'sawtooth',.06)}
  else if(k=='whoosh'){hit(t,1.6,.2,400);const o=AU.ctx.createOscillator(),g=AU.ctx.createGain();o.frequency.setValueAtTime(180,t);o.frequency.exponentialRampToValueAtTime(1400,t+1.5);g.gain.setValueAtTime(.0001,t);g.gain.linearRampToValueAtTime(.12,t+1.2);g.gain.exponentialRampToValueAtTime(.0001,t+1.7);o.connect(g);g.connect(AU.master);g.connect(AU.wet);o.start(t);o.stop(t+1.8)}}
['click','keydown','touchend'].forEach(ev=>document.addEventListener(ev,auStart,{passive:true}));
document.addEventListener('click',e=>{const b=e.target.closest&&e.target.closest('button');if(b&&b.id!='mute')sfx('tap')});
document.addEventListener('visibilitychange',()=>{if(!AU.ctx)return;if(document.hidden)AU.ctx.suspend();else if(AU.on)AU.ctx.resume()});

/* ---------- geometry ---------- */
function pt(cx,cy,r,a){const t=a*Math.PI/180;return [+(cx+r*Math.cos(t)).toFixed(1),+(cy-r*Math.sin(t)).toFixed(1)]}
function angleSVG(deg,rot,L){
  const cx=150,cy=120,R=88;
  const p1=pt(cx,cy,R,rot),p2=pt(cx,cy,R,rot+deg),l1=pt(cx,cy,R+17,rot),l2=pt(cx,cy,R+17,rot+deg);
  const s=pt(cx,cy,32,rot),e=pt(cx,cy,32,rot+deg);
  let mark;
  if(deg==90){const a=pt(cx,cy,24,rot),b=pt(cx,cy,24,rot+90),c=pt(cx,cy,24*Math.SQRT2,rot+45);
    mark=`<path d="M${a} L${c} L${b} L${cx},${cy} Z" fill="rgba(255,209,102,.25)" stroke="#ffd166" stroke-width="2"/>`}
  else mark=`<path d="M${cx},${cy} L${s} A32 32 0 0 0 ${e} Z" fill="rgba(255,209,102,.25)" stroke="#ffd166" stroke-width="2"/>`;
  const lb=(p,t)=>`<text x="${p[0]}" y="${p[1]}" text-anchor="middle" dominant-baseline="central" font-size="17" font-weight="700" fill="#f6f3ff">${t}</text>`;
  const lv=pt(cx,cy,-18,rot+deg/2);
  return `<svg viewBox="0 0 300 240" role="img" aria-label="รูปมุม">
  <line x1="${cx}" y1="${cy}" x2="${p1[0]}" y2="${p1[1]}" stroke="#6aa6ff" stroke-width="5" stroke-linecap="round"/>
  <line x1="${cx}" y1="${cy}" x2="${p2[0]}" y2="${p2[1]}" stroke="#6aa6ff" stroke-width="5" stroke-linecap="round"/>
  ${mark}<circle cx="${cx}" cy="${cy}" r="5" fill="#fff"/>
  <circle cx="${p1[0]}" cy="${p1[1]}" r="4" fill="#fff"/><circle cx="${p2[0]}" cy="${p2[1]}" r="4" fill="#fff"/>
  ${lb(l1,L[0])}${lb(l2,L[2])}${lb(lv,L[1])}</svg>`}

const PX=170,PY=172,PR=150;
function wedgeD(val,flip){
  const b=flip?180:0,phi=flip?180-val:val,s=pt(PX,PY,42,b),e=pt(PX,PY,42,phi);
  return `M${PX},${PY} L${s} A42 42 0 0 ${flip?1:0} ${e} Z`}
function protoSVG(val,flip,id){
  let s=`<svg id="${id}" class="proto" viewBox="0 0 340 190" role="img" aria-label="โพรแทรกเตอร์">
  <path d="M${PX-PR},${PY} A${PR} ${PR} 0 0 1 ${PX+PR},${PY} Z" fill="rgba(160,200,255,.12)" stroke="#9fb6ff" stroke-width="1.5"/>`;
  for(let a=0;a<=180;a+=5){const m=a%10==0,p=pt(PX,PY,PR,a),q=pt(PX,PY,PR-(m?12:6),a);
    s+=`<line x1="${p[0]}" y1="${p[1]}" x2="${q[0]}" y2="${q[1]}" stroke="#9fb6ff" stroke-width="${m?1.5:1}"/>`;
    if(m){const o=pt(PX,PY,PR-25,a),n=pt(PX,PY,PR-41,a);
      s+=`<text x="${o[0]}" y="${o[1]}" text-anchor="middle" dominant-baseline="central" font-size="9.5" fill="#ffd166">${a}</text>`;
      s+=`<text x="${n[0]}" y="${n[1]}" text-anchor="middle" dominant-baseline="central" font-size="9.5" fill="#5eead4">${180-a}</text>`}}
  const phi=flip?180-val:val,end=pt(PX,PY,PR+14,phi);
  s+=`<path id="${id}-w" d="${wedgeD(val,flip)}" fill="rgba(255,209,102,.28)"/>
  <line x1="${PX}" y1="${PY}" x2="${flip?PX-PR-12:PX+PR+12}" y2="${PY}" stroke="#6aa6ff" stroke-width="4" stroke-linecap="round"/>
  <line id="${id}-a" x1="${PX}" y1="${PY}" x2="${end[0]}" y2="${end[1]}" stroke="#ffd166" stroke-width="4" stroke-linecap="round"/>
  <circle cx="${PX}" cy="${PY}" r="5" fill="#fff"/></svg>`;
  return s}
function setProto(id,val,flip){
  const e=pt(PX,PY,PR+14,flip?180-val:val),a=$('#'+id+'-a');
  a.setAttribute('x2',e[0]);a.setAttribute('y2',e[1]);$('#'+id+'-w').setAttribute('d',wedgeD(val,flip))}

/* ---------- question generators ---------- */
const LET=['A','B','C','D','E','F','K','M','N','P','Q','R','S','T','X','Y','Z'];
function genTypes(){
  return shuffle(['acute','right','obtuse','straight']).slice(0,3).map(k=>{
    const d=k=='acute'?ri(2,8)*10:k=='right'?90:k=='obtuse'?ri(10,17)*10:180;
    const L=shuffle(LET).slice(0,3);
    return {kind:'choice',text:'มุมในรูปเป็นมุมชนิดใด?',svg:angleSVG(d,ri(0,359),L),
      options:shuffle(Object.keys(T)).map(x=>({t:T[x][0],ok:x==k})),
      explain:`มุมนี้เป็น <b>${T[k][0]}</b> เพราะมีขนาด${T[k][1]}`}})}
function genNames(){
  return [0,1].map(()=>{
    const [x,v,y]=shuffle(LET).slice(0,3),d=shuffle([30,40,50,60,70,110,120,130,140]).pop();
    const opts=[[`∠${x}${v}${y}`,1],[`∠${v}${x}${y}`,0],[`∠${x}${y}${v}`,0],[`∠${y}${x}${v}`,0]];
    return {kind:'choice',text:'ข้อใดอ่านชื่อมุมในรูปได้ถูกต้อง?',svg:angleSVG(d,ri(0,359),[x,v,y]),
      options:shuffle(opts).map(o=>({t:o[0],ok:!!o[1]})),
      explain:`จุดยอดของมุมคือจุด <b>${v}</b> การอ่านชื่อมุมต้องเขียนจุดยอดไว้ <b>ตรงกลาง</b> จึงอ่านว่า ∠${x}${v}${y}`}})}
function genMeasure(){
  const ds=shuffle([20,30,40,50,60,70,80,100,110,120,130,140,150,160]).slice(0,N);
  const fl=shuffle([false,false,true,true,Math.random()<.5]);
  return ds.map((d,i)=>{
    const f=fl[i];
    const opts=[d,180-d,d+10,d-10];
    return {kind:'choice',text:'มุมสีทองในรูปวัดได้กี่องศา?',
      svg:protoSVG(d,f,'p'+i),
      options:shuffle(opts).map(o=>({t:o+'°',ok:o==d})),
      explain:`วางจุดศูนย์กลางไว้ที่จุดยอด ให้เส้นฐานตรงกับเลข 0 แล้วอ่านค่าจาก<b>${f?'สเกลวงใน (สีเขียวน้ำทะเล)':'สเกลวงนอก (สีทอง)'}</b> ได้ <b>${d}°</b> เป็น${T[typeOf(d)][0]} (ระวัง! ถ้าอ่านผิดสเกลจะได้ ${180-d}°)`}})}
function genBuild(){
  const ts=shuffle([30,40,45,60,70,90,110,120,135,150,160]).slice(0,N),fl=shuffle([false,false,false,true,true]);
  return ts.map((t,i)=>({kind:'build',target:t,flip:fl[i],id:'b'+i,
    text:`ลากเส้นสีทอง (หรือใช้แถบเลื่อน) เพื่อสร้างมุม ${t}°`,
    explain:`${t}° เป็น${T[typeOf(t)][0]} เส้นฐานสีน้ำเงินอยู่ด้าน${fl[i]?'ซ้าย ใช้สเกลวงใน':'ขวา ใช้สเกลวงนอก'} ให้เส้นสีทองชี้ตรงเลข ${t}`}))}

/* ---------- review station ---------- */
const FIG=['จุด','เส้นตรง','ส่วนของเส้นตรง','รังสี','มุม'];
const FEX={'จุด':'ใช้บอกตำแหน่ง ไม่มีความยาวหรือความกว้าง','เส้นตรง':'ต่อออกไปได้ไม่สิ้นสุดทั้งสองทาง (ลูกศรสองหัว) จึงไม่มีจุดปลาย','ส่วนของเส้นตรง':'มีจุดปลาย 2 จุด วัดความยาวได้','รังสี':'มีจุดเริ่มต้น 1 จุด และต่อออกไปไม่สิ้นสุดทางเดียว (ลูกศรหัวเดียว)','มุม':'เกิดจากรังสี 2 เส้นที่มีจุดเริ่มต้นร่วมกัน เรียกจุดนั้นว่าจุดยอด'};
function dotLab(p,t,rot){const l=pt(p[0],p[1],18,rot+90);return `<circle cx="${p[0]}" cy="${p[1]}" r="5" fill="#fff"/><text x="${l[0]}" y="${l[1]}" text-anchor="middle" dominant-baseline="central" font-size="17" font-weight="700" fill="#f6f3ff">${t}</text>`}
function figSVG(k,L,rot){
  const P=r=>pt(150,80,r,rot),st='stroke="#6aa6ff" stroke-width="4" stroke-linecap="round"';
  const defs='<defs><marker id="ah" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="11" refY="7" orient="auto-start-reverse"><path d="M0,0 L14,7 L0,14 Z" fill="#6aa6ff"/></marker></defs>';
  const ln=(a,e,m)=>`<line x1="${a[0]}" y1="${a[1]}" x2="${e[0]}" y2="${e[1]}" ${st} ${m}/>`;
  let b='';
  if(k=='จุด')b=dotLab([150,80],L[0],0);
  else if(k=='เส้นตรง')b=ln(P(-122),P(122),'marker-start="url(#ah)" marker-end="url(#ah)"')+dotLab(P(-45),L[0],rot)+dotLab(P(45),L[1],rot);
  else if(k=='ส่วนของเส้นตรง')b=ln(P(-90),P(90),'')+dotLab(P(-90),L[0],rot)+dotLab(P(90),L[1],rot);
  else b=ln(P(-90),P(122),'marker-end="url(#ah)"')+dotLab(P(-90),L[0],rot)+dotLab(P(10),L[1],rot);
  return `<svg viewBox="0 0 300 160" role="img" aria-label="รูปเรขาคณิต">${defs}${b}</svg>`}
function genReview(){
  const qs=shuffle(FIG).map(k=>{
    const L=shuffle(LET).slice(0,3),svg=k=='มุม'?angleSVG(ri(4,12)*10,ri(0,359),L):figSVG(k,L,ri(-22,22));
    const others=shuffle(FIG.filter(x=>x!=k)).slice(0,3);
    return {kind:'choice',text:'รูปที่เห็นคืออะไร?',svg,options:shuffle([k].concat(others)).map(x=>({t:x,ok:x==k})),explain:`รูปนี้คือ <b>${k}</b> ${FEX[k]}`}});
  const [A,B]=shuffle(LET).slice(0,2);
  qs.push({kind:'choice',text:'รังสีในรูปเขียนแทนด้วยข้อใด?',svg:figSVG('รังสี',[A,B],ri(-22,22)),
    options:shuffle([[`รังสี ${A}${B}`,1],[`รังสี ${B}${A}`,0],[`ส่วนของเส้นตรง ${A}${B}`,0],[`เส้นตรง ${A}${B}`,0]]).map(o=>({t:o[0],ok:!!o[1]})),
    explain:`รังสีเขียนจุดเริ่มต้นก่อน แล้วตามด้วยจุดที่รังสีผ่าน รูปนี้เริ่มที่จุด ${A} ผ่านจุด ${B} จึงเขียนว่า <b>รังสี ${A}${B}</b>`});
  const P=[['ข้อใดมีจุดปลาย 2 จุด และวัดความยาวได้?','ส่วนของเส้นตรง'],['ข้อใดมีจุดเริ่มต้น 1 จุด และต่อออกไปได้ไม่สิ้นสุดทางเดียว?','รังสี'],['ข้อใดต่อออกไปได้ไม่สิ้นสุดทั้งสองทาง?','เส้นตรง']][ri(0,2)];
  qs.push({kind:'choice',text:P[0],svg:'',options:shuffle(['จุด','เส้นตรง','ส่วนของเส้นตรง','รังสี']).map(x=>({t:x,ok:x==P[1]})),explain:`คำตอบคือ <b>${P[1]}</b> ${FEX[P[1]]}`});
  return qs}

/* ---------- screens ---------- */
function menu(){auVol(.5);
  const total=state.stars.reduce((a,b)=>a+b,0),done=state.stars.every(s=>s>0);
  main.innerHTML=`<section class="card">
  <div class="sign">ชานชาลา 7½</div>
  <h1>สถานีมุมมหัศจรรย์</h1>
  <div class="owl"><div class="e">🦉</div><div class="bubble">ยินดีต้อนรับ${state.name?' '+esc(state.name):'นักเดินทางตัวน้อย'}! รถไฟเวทมนตร์ขบวนสุดท้ายกำลังจะออก ตั๋วของเธอคือความรู้เรื่อง <b>มุม</b> ตอบคำถามให้ถูกเพื่อสะสมพลังเวท แล้วไปให้ถึงโรงเรียนเวทมนตร์ปราสาทดาวกันเถอะ เริ่มที่ <b>สถานีทบทวน</b> ก่อนนะ</div></div>
  ${done?`<div class="fb good"><b>🎉 ขบวนรถไฟถึงปราสาทดาวแล้ว!</b><p>เธอผ่านครบทุกชานชาลา ได้ดาวรวม ${total}/${stations.length*3} ดวง ลองเล่นซ้ำเพื่อเก็บดาวให้ครบได้นะ</p></div>`:''}
  <div class="stations">${stations.map((s,i)=>`<button class="st" onclick="${i?`start(${i})`:'lesson(0)'}"><span class="ic">${s.ic}</span><span><b>${s.n}</b><small>${s.t}</small></span><span class="stars">${'⭐'.repeat(state.stars[i])+'☆'.repeat(3-state.stars[i])}</span></button>`).join('')}</div>
  <div class="note">เนื้อหา: ทบทวนจุด เส้นตรง ส่วนของเส้นตรง รังสี · ส่วนประกอบและการเรียกชื่อมุม · ชนิดของมุม (แหลม ฉาก ป้าน ตรง) · การวัดมุมและสร้างมุมด้วยโพรแทรกเตอร์ (หน่วยองศา)</div>
  <div class="credit">ผู้จัดทำ ครูวิรัลพัชษ์ สว่างเดือน</div>
  </section>`}
const esc=s=>s.replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
/* ---------- intro ---------- */
function intro(){
  $('.top').style.display='none';
  const W=[[70,45],[70,75],[185,35],[195,65],[185,95],[128,80],[258,75],[310,60],[318,90],[100,105],[220,100],[340,95]].map((w,i)=>`<rect class="win" x="${w[0]}" y="${w[1]}" width="5" height="8" style="animation-delay:${(i%5)*.5}s"/>`).join('');
  const L=['✉️ จดหมายเชิญจากโรงเรียนเวทมนตร์ปราสาทดาว','เธอได้รับเลือกให้เป็นนักเรียนใหม่!','ขบวนรถไฟเวทมนตร์ออกจากชานชาลา 7½ ตอนเที่ยงคืน','ตั๋วจะใช้ได้ เมื่อเธอพิสูจน์ความรู้เรื่อง “มุม” ครบทุกสถานี 🪄'];
  main.innerHTML=`<section class="intro"><div class="moon"></div>
  <svg class="castle" viewBox="0 -20 400 150" preserveAspectRatio="xMidYMax slice" aria-hidden="true"><g fill="#0a0c2a"><rect x="30" y="70" width="340" height="60"/><rect x="60" y="30" width="30" height="100"/><polygon points="55,30 75,-5 95,30"/><rect x="170" y="20" width="40" height="110"/><polygon points="165,20 190,-20 215,20"/><rect x="300" y="45" width="30" height="85"/><polygon points="295,45 315,12 335,45"/><rect x="120" y="55" width="20" height="75"/><polygon points="116,55 130,28 144,55"/><rect x="250" y="50" width="22" height="80"/><polygon points="246,50 261,22 276,50"/></g>${W}</svg>
  <div class="owlfly">🦉✉️</div>
  <div class="ibox"><div class="sign">ชานชาลา 7½</div>
  <h1 class="ititle">สถานีมุมมหัศจรรย์</h1><div class="sub">การผจญภัยของนักเดินทางเวทมนตร์ · ขบวนสุดท้ายออกเที่ยงคืน</div>
  <div class="letter">${L.map((t,i)=>`<span style="animation-delay:${.8+i*.9}s">${t}</span>`).join('')}</div>
  <input id="nm" class="nmi" maxlength="16" placeholder="ใส่ชื่อนักเดินทางของเธอ" aria-label="ชื่อ"><br>
  <button class="btn go" onclick="go()">🎫 รับตั๋วเวทมนตร์ & เริ่มผจญภัย</button><div class="sub" style="margin-top:10px">🔊 แตะหน้าจอเพื่อเปิดดนตรีผจญภัย</div><div class="credit">ผู้จัดทำ ครูวิรัลพัชษ์ สว่างเดือน</div></div>
  <div class="rails"><span class="trn">🚂<i>💨</i></span></div></section>`}
function go(){auStart();sfx('whistle');sfx('whoosh');
  state.name=($('#nm').value||'').trim().slice(0,16);
  const o=document.createElement('div');o.className='portal';
  o.innerHTML='<div class="ring"></div><div class="ptxt">🧱 ➜ ✨<br>กำลังวิ่งผ่านกำแพงอิฐ<br>เข้าสู่ชานชาลา 7½…</div>';
  document.body.appendChild(o);
  setTimeout(()=>{$('.top').style.display='';menu();o.classList.add('out');setTimeout(()=>o.remove(),700)},1700)}

/* ---------- lesson (teaching media) ---------- */
const DEFS='<defs><marker id="ah" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="11" refY="7" orient="auto-start-reverse"><path d="M0,0 L14,7 L0,14 Z" fill="#6aa6ff"/></marker></defs>';
const LES=[
 {ic:'📍',t:'จุด',say:'จุดคือ “ตำแหน่ง” เล็ก ๆ ไม่มีความยาวและความกว้าง เหมือนจุดที่เธอยืนรอรถไฟบนชานชาลา ลองแตะบนแผนที่เพื่อวางจุดดูสิ!',facts:['บอกตำแหน่ง','ไม่มีความยาว','ตั้งชื่อด้วยตัวอักษร เช่น จุด A'],hint:'👆 แตะที่ว่างเพื่อวางจุด (ได้สูงสุด 6 จุด) · ลากจุดเพื่อย้ายได้'},
 {ic:'↔️',t:'เส้นตรง',say:'เส้นตรงเหมือนรางรถไฟที่ยาวไปไกลแสนไกลทั้งสองทาง! ลองลากจุด A และ B แล้วดูว่าเส้นยังยาวไม่สิ้นสุดเสมอ',facts:['ต่อไม่สิ้นสุดทั้ง 2 ทาง','ไม่มีจุดปลาย','เขียนว่า เส้นตรง AB'],hint:'👆 ลากจุด A และจุด B'},
 {ic:'📏',t:'ส่วนของเส้นตรง',say:'ส่วนของเส้นตรงคือรางช่วงสั้น ๆ ระหว่างสองสถานี มีจุดปลายสองข้าง จึงวัดความยาวได้ ลองลากแล้วดูความยาวเปลี่ยนไป!',facts:['มีจุดปลาย 2 จุด','วัดความยาวได้','เขียนว่า ส่วนของเส้นตรง AB'],hint:'👆 ลากจุดปลายทั้งสอง (1 ช่อง = ช่องตารางหนึ่งช่อง)'},
 {ic:'🔦',t:'รังสี',say:'รังสีเหมือนลำแสงจากไม้กายสิทธิ์ เริ่มที่จุด A แล้วพุ่งผ่านจุด B ไปไม่สิ้นสุดทางเดียว',facts:['มีจุดเริ่มต้น 1 จุด','ต่อไม่สิ้นสุดทางเดียว','เขียนจุดเริ่มต้นก่อน: รังสี AB'],hint:'👆 ลากจุด B เพื่อเปลี่ยนทิศ · ลากจุด A เพื่อย้ายจุดเริ่มต้น'},
 {ic:'📐',t:'มุม',say:'เอารังสีสองเส้นที่เริ่มจากจุดเดียวกันมาประกบกัน ก็เกิดเป็น “มุม” จุดเริ่มต้นร่วมเรียกว่า จุดยอด ลองลากจุด A หรือ C ดูสิ!',facts:['รังสี 2 เส้นเริ่มจากจุดเดียวกัน','จุดตรงกลางคือจุดยอด','เขียนว่า ∠ABC (จุดยอดอยู่กลาง)'],hint:'👆 ลากจุด A หรือ C เพื่อเปิด-ปิดมุม (ตัวเลขคือขนาดมุม ไว้เรียนวัดมุมที่ชานชาลา 2)'}];
const SUM=[['📍','จุด','—','—','จุด A'],['↔️','เส้นตรง','ไม่มี','2 ทาง','เส้นตรง AB'],['📏','ส่วนของเส้นตรง','จุดปลาย 2 จุด','ไม่มี','ส่วนของเส้นตรง AB'],['🔦','รังสี','จุดเริ่มต้น 1 จุด','1 ทาง','รังสี AB'],['📐','มุม','จุดยอด 1 จุด','รังสี 2 เส้น','∠ABC']];
const NM='ABCDEF',LP=[0,[[90,110],[220,80]],[[80,120],[230,90]],[[90,130],[200,70]],[[262,140],[120,140],[190,40]]],LS={k:0,p:[],d:-1};
const dist=(a,b)=>Math.hypot(a[0]-b[0],a[1]-b[1]);
const unit=(a,b)=>{const l=dist(a,b)||1;return [(b[0]-a[0])/l,(b[1]-a[1])/l]};
function edge(a,d){let t=1e9;
  if(d[0]>1e-6)t=Math.min(t,(306-a[0])/d[0]);if(d[0]<-1e-6)t=Math.min(t,(14-a[0])/d[0]);
  if(d[1]>1e-6)t=Math.min(t,(186-a[1])/d[1]);if(d[1]<-1e-6)t=Math.min(t,(14-a[1])/d[1]);
  return [a[0]+d[0]*t,a[1]+d[1]*t]}
function demoInner(){
  const k=LS.k,p=LS.p;
  const tx=(q,t,dy=-16,sz=17)=>`<text x="${q[0]}" y="${Math.max(14,Math.min(196,q[1]+dy))}" text-anchor="middle" font-size="${sz}" font-weight="700" fill="#f6f3ff">${t}</text>`;
  const dot=(q,c='#ffd166')=>`<circle cx="${q[0]}" cy="${q[1]}" r="9" fill="${c}" stroke="#fff" stroke-width="2"/>`;
  const ln=(a,e,m='')=>`<line x1="${a[0].toFixed(1)}" y1="${a[1].toFixed(1)}" x2="${e[0].toFixed(1)}" y2="${e[1].toFixed(1)}" stroke="#6aa6ff" stroke-width="5" stroke-linecap="round" ${m}/>`;
  let s='';
  if(k==0)p.forEach((q,i)=>s+=dot(q)+tx(q,'จุด '+NM[i]));
  else if(k==1){const d=unit(p[0],p[1]);s=ln(edge(p[0],[-d[0],-d[1]]),edge(p[0],d),'marker-start="url(#ah)" marker-end="url(#ah)"')+dot(p[0])+tx(p[0],'A')+dot(p[1])+tx(p[1],'B')}
  else if(k==2){let g='';for(let x=20;x<320;x+=20)g+=`<line x1="${x}" y1="0" x2="${x}" y2="200" stroke="rgba(160,200,255,.15)"/>`;for(let y=20;y<200;y+=20)g+=`<line x1="0" y1="${y}" x2="320" y2="${y}" stroke="rgba(160,200,255,.15)"/>`;
    const m=[(p[0][0]+p[1][0])/2,(p[0][1]+p[1][1])/2];
    s=g+ln(p[0],p[1])+dot(p[0])+tx(p[0],'A')+dot(p[1])+tx(p[1],'B')+`<text x="${m[0]}" y="${Math.min(m[1]+28,194)}" text-anchor="middle" font-size="15" font-weight="700" fill="#ffd166">ยาว ${(dist(p[0],p[1])/20).toFixed(1)} ช่อง</text>`}
  else if(k==3){const d=unit(p[0],p[1]);s=ln(p[0],edge(p[0],d),'marker-end="url(#ah)"')+dot(p[0],'#5eead4')+tx(p[0],'A')+tx(p[0],'จุดเริ่มต้น',30,13)+dot(p[1])+tx(p[1],'B')}
  else{const [A,V,C]=p,ang=q=>Math.atan2(V[1]-q[1],q[0]-V[0])*180/Math.PI;
    const a1=ang(A),a2=ang(C);let df=((a2-a1)%360+360)%360,st=a1,en=a2;if(df>180){st=a2;en=a1;df=360-df}
    const s0=pt(V[0],V[1],34,st),e0=pt(V[0],V[1],34,en),mid=pt(V[0],V[1],58,st+df/2);
    s=ln(V,edge(V,unit(V,A)),'marker-end="url(#ah)"')+ln(V,edge(V,unit(V,C)),'marker-end="url(#ah)"')
     +`<path d="M${V[0]},${V[1]} L${s0} A34 34 0 0 0 ${e0} Z" fill="rgba(255,209,102,.3)" stroke="#ffd166" stroke-width="2"/>`
     +dot(A)+tx(A,'A')+dot(C)+tx(C,'C')+dot(V,'#5eead4')+tx(V,'B',28)+tx(V,'จุดยอด',44,12)
     +`<text x="${mid[0]}" y="${mid[1]}" text-anchor="middle" dominant-baseline="central" font-size="15" font-weight="700" fill="#ffd166">${Math.round(df)}°</text>`}
  return s}
function clearPts(){LS.p=[];$('#dm').innerHTML=''}
function initDemo(){
  const svg=$('#demo'),g=$('#dm'),draw=()=>g.innerHTML=demoInner();draw();
  const xy=e=>{const r=svg.getBoundingClientRect();return [Math.max(14,Math.min(306,(e.clientX-r.left)*320/r.width)),Math.max(14,Math.min(186,(e.clientY-r.top)*200/r.height))]};
  svg.onpointerdown=e=>{const q=xy(e),p=LS.p;let h=-1,b=30;p.forEach((c,i)=>{const d=dist(c,q);if(d<b){b=d;h=i}});
    if(h>=0){LS.d=h;svg.setPointerCapture(e.pointerId)}else if(LS.k==0&&p.length<6){p.push(q);draw()}};
  svg.onpointermove=e=>{if(LS.d<0)return;const q=xy(e),p=LS.p;
    if(LS.k>0&&p.some((c,i)=>i!=LS.d&&dist(q,c)<18))return;
    p[LS.d]=q;draw()};
  svg.onpointerup=svg.onpointercancel=()=>LS.d=-1}
function lesson(k){auVol(.35);
  LS.k=k;LS.d=-1;LS.p=(k>0&&k<5)?LP[k].map(q=>q.slice()):[];
  const dots=[0,1,2,3,4,5].map(i=>`<span class="sdot ${i==k?'on':i<k?'dn':''}"></span>`).join('');
  let body;
  if(k<5){const L=LES[k];
    body=`<h2>${L.ic} ${L.t}</h2><div class="owl"><div class="e">🦉</div><div class="bubble">${L.say}</div></div>
    <div class="fig"><svg id="demo" class="proto" viewBox="0 0 320 200" role="img" aria-label="สื่อการสอนแบบลากได้">${DEFS}<g id="dm"></g></svg></div>
    <div class="hint">${L.hint} ${k==0?'<button class="btn alt" style="min-height:36px;padding:2px 12px;font-size:15px" onclick="clearPts()">ล้างจุด</button>':''}</div>
    <div class="chips">${L.facts.map(f=>`<span class="chip">${f}</span>`).join('')}</div>`;
  }else body=`<h2>🌟 สรุปสิ่งที่ได้เรียน</h2><div class="owl"><div class="e">🦉</div><div class="bubble">เก่งมาก! เธอรู้จักทั้ง 5 อย่างแล้ว จำไว้ว่า <b>รังสี 2 เส้นที่เริ่มจากจุดเดียวกัน</b> ประกบกันเป็นมุม พร้อมไปทำแบบฝึกหัดหรือยัง?</div></div>
    <div class="tw"><table class="tb"><tr><th>ชื่อ</th><th>จุดสำคัญ</th><th>ต่อไม่สิ้นสุด</th><th>เขียนว่า</th></tr>${SUM.map(r=>`<tr><td>${r[0]} ${r[1]}</td><td>${r[2]}</td><td>${r[3]}</td><td>${r[4]}</td></tr>`).join('')}</table></div>`;
  main.innerHTML=`<section class="card"><div class="meta"><span>🔭 สถานีทบทวน · บทเรียน</span><span>${k+1}/6</span></div><div class="sdots">${dots}</div>${body}
    <div class="row" style="justify-content:space-between">${k?`<button class="btn alt" onclick="lesson(${k-1})">← ย้อนกลับ</button>`:'<button class="btn alt" onclick="menu()">← สถานี</button>'}${k<5?`<button class="btn" onclick="lesson(${k+1})">ถัดไป →</button>`:`<button class="btn" onclick="start(0)">ไปทำแบบฝึกหัด 🎫</button>`}</div></section>`;
  if(k<5)initDemo();window.scrollTo({top:0})}

function start(i){
  state.cur=i;state.qi=0;state.right=0;
  state.qs=i==0?genReview():i==1?shuffle(genTypes().concat(genNames())):i==2?genMeasure():genBuild();
  renderQ()}
function track(){
  const N=state.qs.length,dots=Array.from({length:N+1},(_,i)=>`<span class="dot ${i<=state.qi?'on':''}" style="left:calc((100% - 14px) * ${i/N})"></span>`).join('');
  return `<div class="track"><div class="rail"></div>${dots}<span class="train" style="left:calc((100% - 34px) * ${state.qi/N})">🚂</span></div>`}
function renderQ(){auVol(.22);
  const q=state.qs[state.qi],st=stations[state.cur];state.locked=false;state.tries=0;
  let body;
  if(q.kind=='choice'){
    body=`${q.svg?`<div class="fig">${q.svg}</div>`:''}<div class="opts">${q.options.map((o,i)=>`<button class="opt" data-i="${i}">${o.t}</button>`).join('')}</div>`;
  }else{
    body=`<div class="fig">${protoSVG(0,q.flip,q.id)}</div>
    <div class="ctrl"><input id="sl" type="range" min="0" max="180" value="0" aria-label="ขนาดมุม"><div class="read" id="rd">0°</div></div>
    <div class="row"><button class="btn" id="chk">ตรวจคำตอบ 🪄</button></div>`;
  }
  main.innerHTML=`<section class="card">
    <div class="meta"><span>${st.ic} ${st.n}: ${st.t}</span><span>ข้อ ${state.qi+1}/${state.qs.length}</span></div>
    ${track()}<div class="q">${q.text}</div>${body}<div id="fb"></div></section>`;
  if(q.kind=='choice')main.querySelectorAll('.opt').forEach(b=>b.onclick=()=>pick(+b.dataset.i));
  else initBuild(q);
  window.scrollTo({top:0})}
function feedback(ok,html,q){if(!ok)sfx('bad');
  const last=state.qi==state.qs.length-1;
  $('#fb').innerHTML=`<div class="fb ${ok?'good':'bad'}"><b>${ok?'ถูกต้อง! ✨ +10 พลังเวท':'ยังไม่ถูก ไม่เป็นไรนะ 🦉'}</b><p>${html}</p><button class="btn" onclick="next()">${last?'ดูผลคะแนน 🎫':'ข้อถัดไป →'}</button></div>`;
  $('#fb').scrollIntoView({behavior:'smooth',block:'nearest'})}
function award(){sfx('ok');state.right++;state.score+=10;$('#score').textContent=state.score}
function pick(i){
  if(state.locked)return;state.locked=true;
  const q=state.qs[state.qi],ok=q.options[i].ok;
  main.querySelectorAll('.opt').forEach((b,j)=>{b.disabled=true;if(q.options[j].ok)b.classList.add('ok');else if(j==i)b.classList.add('bad')});
  if(ok)award();
  feedback(ok,q.explain,q)}
function initBuild(q){
  let val=0;const svg=$('#'+q.id),sl=$('#sl'),rd=$('#rd');
  const set=v=>{val=Math.max(0,Math.min(180,Math.round(v)));sl.value=val;rd.textContent=val+'°';setProto(q.id,val,q.flip)};
  sl.oninput=()=>{if(!state.locked)set(+sl.value)};
  let down=false;
  const move=e=>{if(!down||state.locked)return;const r=svg.getBoundingClientRect(),k=r.width/340,
    x=(e.clientX-r.left)/k,y=(e.clientY-r.top)/k;
    let a=y>PY?(x>PX?0:180):Math.atan2(PY-y,x-PX)*180/Math.PI;
    set(q.flip?180-a:a)};
  svg.onpointerdown=e=>{down=true;svg.setPointerCapture(e.pointerId);move(e)};
  svg.onpointermove=move;svg.onpointerup=svg.onpointercancel=()=>down=false;
  $('#chk').onclick=()=>{
    if(state.locked)return;
    const diff=Math.abs(val-q.target);
    if(diff<=3){state.locked=true;award();$('#chk').disabled=true;
      feedback(true,`เธอสร้างมุม ${q.target}° ได้ (ตอนนี้ได้ ${val}°) ${q.explain}`,q)}
    else if(state.tries==0){state.tries=1;
      $('#fb').innerHTML=`<div class="fb bad"><b>ยังไม่ตรงนะ</b><p>ตอนนี้ได้ ${val}° ซึ่ง${val>q.target?'มากเกินไป':'น้อยเกินไป'}อยู่ลองปรับอีกครั้งนะ (ใช้อีก 1 โอกาส) 🔍</p></div>`}
    else{state.locked=true;set(q.target);$('#chk').disabled=true;
      feedback(false,`มุมที่ถูกต้องคือ ${q.target}° (เส้นสีทองถูกปรับให้แล้ว) ${q.explain}`,q)}}}
function next(){state.qi++;state.qi>=state.qs.length?finish():renderQ()}
function finish(){sfx('win');
  const n=state.qs.length,r=state.right,s=r==n?3:r>=n*.6?2:r>=1?1:0,i=state.cur;
  state.stars[i]=Math.max(state.stars[i],s);
  const msg=s==3?'เก่งที่สุดในสถานี! เธอคือนักเวทมุมตัวจริง':s==2?'ยอดเยี่ยม! อีกนิดเดียวก็ได้ดาวครบแล้ว':s==1?'ผ่านแล้ว! ลองเล่นอีกครั้งเพื่อเก็บดาวเพิ่ม':'ไม่เป็นไร ฝึกอีกนิดแล้วจะเก่งขึ้นแน่นอน';
  main.innerHTML=`<section class="card"><div class="big">🎫</div><h2 style="text-align:center">${stations[i].n} สำเร็จ!</h2>
  <p style="text-align:center;font-size:30px;margin:.2em 0">${'⭐'.repeat(s)+'☆'.repeat(3-s)}</p>
  <p style="text-align:center">ตอบถูก <b>${r}/${n}</b> ข้อ · พลังเวทรวม <b>${state.score}</b></p>
  <div class="owl"><div class="e">🦉</div><div class="bubble">${msg}</div></div>
  <div class="row" style="justify-content:center"><button class="btn" onclick="start(${i})">เล่นชานชาลานี้อีกครั้ง</button>${i==0?'<button class="btn alt" onclick="lesson(0)">ดูบทเรียนอีกครั้ง 📖</button>':''}${i<stations.length-1?`<button class="btn alt" onclick="start(${i+1})">ไปต่อ: ${stations[i+1].n} →</button>`:''}<button class="btn alt" onclick="menu()">กลับสู่สถานี</button></div></section>`;
  window.scrollTo({top:0})}
intro();
</script>
</body>
</html>
