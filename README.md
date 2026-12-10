<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#160f1c">
<title>For Mummy — A Birthday Surprise</title>
<style>
:root{--gold:#e8c987;--cream:#fff5e5;--rose:#d99a9f;--ink:#160f1c;--muted:#c9b9b1}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(ellipse at 50% 0%,#493044 0%,#211724 45%,#100d14 100%);color:var(--cream);font-family:Georgia,'Times New Roman',serif;min-height:100vh;overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.18;background-image:radial-gradient(#f4d99d 1px,transparent 1px);background-size:47px 47px}
main{width:min(760px,92vw);margin:0 auto;padding:34px 0 60px;position:relative}
.topline{text-align:center;letter-spacing:.28em;text-transform:uppercase;color:var(--gold);font:11px Arial,sans-serif}
h1,h2,p{margin-top:0}h1{font-weight:400;font-size:clamp(42px,9vw,76px);line-height:1.02;margin:20px 0 16px}
h2{font-weight:400;font-size:clamp(29px,6vw,43px);margin-bottom:12px}
.gold{color:var(--gold)}.center{text-align:center}
.card{border:1px solid #b99b6655;background:linear-gradient(145deg,#ffffff0d,#ffffff04);border-radius:24px;padding:clamp(22px,5vw,42px);box-shadow:0 25px 80px #0006;backdrop-filter:blur(8px)}
.hero{min-height:78vh;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center}
.ornament{font-size:38px;color:var(--gold);letter-spacing:12px;margin:8px 0 20px}
.subtitle{color:var(--muted);font:15px/1.8 Arial,sans-serif;max-width:490px}
button{border:1px solid var(--gold);background:linear-gradient(135deg,#f0d9a9,#c49b5b);color:#211722;padding:15px 25px;border-radius:999px;font: bold 12px Arial,sans-serif;letter-spacing:.13em;text-transform:uppercase;cursor:pointer;transition:.2s}
button:hover{transform:translateY(-2px);filter:brightness(1.08)}button:disabled{opacity:.45;cursor:not-allowed;transform:none}
.ghost{background:transparent;color:var(--cream);border-color:#d9c49b88}
.hidden{display:none!important}
.progress{height:4px;background:#ffffff18;border-radius:9px;margin:22px 0 30px;overflow:hidden}.bar{height:100%;width:0;background:linear-gradient(90deg,var(--rose),var(--gold));transition:width .4s}
.step-label{font:11px Arial,sans-serif;letter-spacing:.2em;color:var(--gold);text-transform:uppercase}
.heartfield{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin:26px 0}
.heart{font-size:clamp(30px,7vw,48px);background:#ffffff0b;border:1px solid #e8c98733;border-radius:17px;padding:13px 4px;cursor:pointer;min-height:78px}
.heart.found{background:#d9a2a21c;border-color:var(--gold);transform:scale(.97)}
.note{font:14px/1.7 Arial,sans-serif;color:var(--muted)}
.options{display:grid;gap:11px;margin:24px 0}.option{width:100%;text-align:left;text-transform:none;letter-spacing:0;font:15px Arial,sans-serif;background:#ffffff09;border:1px solid #e8c98755;color:var(--cream);border-radius:14px}.option.correct{background:#52674766;border-color:#b6d39b}.option.wrong{border-color:#d98d8d;background:#6d303055}
.chest{font-size:90px;margin:22px auto;cursor:pointer;filter:drop-shadow(0 10px 25px #d5a85b55);animation:float 2.5s ease-in-out infinite}
@keyframes float{50%{transform:translateY(-9px)}}
.giftbox{border:1px solid var(--gold);padding:28px;border-radius:20px;background:linear-gradient(145deg,#e8c98718,#ffffff08);margin:25px 0}
.signature{font-style:italic;color:var(--gold);font-size:24px}
footer{text-align:center;color:#a99591;font:11px Arial,sans-serif;letter-spacing:.12em;margin-top:30px}
.spark{position:fixed;pointer-events:none;animation:rise 1.8s ease-out forwards;font-size:20px;z-index:5}
@keyframes rise{to{transform:translateY(-130px) rotate(30deg);opacity:0}}
@media(max-width:430px){.heartfield{gap:8px}.heart{min-height:65px}.card{border-radius:19px}}
</style>
</head>
<body>
<main>
  <section id="welcome" class="hero">
    <div class="topline">A celebration of you</div>
    <div class="ornament">✦ ❧ ✦</div>
    <h1>Happy Birthday,<br><span class="gold">Mummy</span></h1>
    <p class="subtitle">Tonight, a little magic has been saved just for you. Follow the golden stars, enjoy a tiny adventure, and unlock a surprise made with all my love.</p>
    <div style="margin:24px 0 30px;color:#e8c987;font-size:22px">✧ &nbsp; ♡ &nbsp; ✧</div>
    <button onclick="begin()">Begin your birthday adventure</button>
    <p class="note" style="margin-top:22px">A little game. A lot of love. ♡</p>
  </section>

  <section id="game" class="hidden">
    <div class="topline">The birthday adventure</div>
    <div class="progress"><div id="bar" class="bar"></div></div>
    <div id="stage1" class="card">
      <div class="step-label">Chapter I · A little sparkle</div>
      <h2>Gather <span class="gold">5 golden hearts</span></h2>
      <p class="note">Tap any five hearts below to collect a little birthday magic.</p>
      <div class="heartfield" id="heartfield"></div>
      <p id="heartcount" class="gold center">0 of 5 collected</p>
      <div class="center"><button id="next1" disabled onclick="showStage(2)">Continue</button></div>
    </div>
    <div id="stage2" class="card hidden">
      <div class="step-label">Chapter II · A tiny question</div>
      <h2>A question from the <span class="gold">heart</span></h2>
      <p class="note">What makes a home feel like the most wonderful place in the world?</p>
      <div class="options">
        <button class="option" onclick="answer(this,false)">A beautiful chandelier</button>
        <button class="option" onclick="answer(this,true)">The love and warmth you give</button>
        <button class="option" onclick="answer(this,false)">A mountain of presents</button>
      </div>
      <p id="answerNote" class="note" aria-live="polite"></p>
      <div class="center"><button id="next2" disabled onclick="showStage(3)">Continue</button></div>
    </div>
    <div id="stage3" class="card center hidden">
      <div class="step-label">Chapter III · The final treasure</div>
      <h2>Your surprise is <span class="gold">almost here</span></h2>
      <p class="note">You found the hearts and followed the clue. Tap the treasure to open your birthday gift.</p>
      <div class="chest" onclick="revealGift()" role="button" aria-label="Open birthday gift">🎁</div>
      <button onclick="revealGift()">Unlock my surprise</button>
    </div>
    <div id="final" class="card center hidden">
      <div class="ornament">✧ ♡ ✧</div>
      <div class="step-label">A gift from my heart</div>
      <h2>For you, <span class="gold">Mummy</span></h2>
      <div class="giftbox">
        <div style="font-size:48px;margin-bottom:12px">💐</div>
        <p style="font-size:21px;line-height:1.65">No treasure could ever be as precious as you. Thank you for your love, your care, and for making life beautiful in a thousand little ways.</p>
        <p class="signature">I always love you ❤️</p>
      </div>
      <p class="note">Your real-world surprise is waiting too. Happy Birthday, Mummy!</p>
      <div class="ornament" style="font-size:27px;margin-bottom:0">✦ ✦ ✦</div>
      <button class="ghost" onclick="celebrate()">Make it sparkle again</button>
    </div>
  </section>
  <footer>MADE WITH LOVE · JUST FOR MUMMY</footer>
</main>
<script>
let found=0, answered=false;
function begin(){document.getElementById('welcome').classList.add('hidden');document.getElementById('game').classList.remove('hidden');buildHearts();showStage(1);celebrate()}
function buildHearts(){const field=document.getElementById('heartfield');const icons=['♡','✦','♥','✧','♡','♥','✦','♡'];field.innerHTML='';icons.forEach((v,i)=>{const b=document.createElement('button');b.className='heart';b.textContent=v;b.setAttribute('aria-label','Collect a heart');b.onclick=()=>{if(b.classList.contains('found')||found>=5)return;b.classList.add('found');b.textContent='💛';found++;document.getElementById('heartcount').textContent=found+' of 5 collected';if(found===5){document.getElementById('next1').disabled=false;celebrate()}};field.appendChild(b)})}
function showStage(n){[1,2,3].forEach(i=>document.getElementById('stage'+i).classList.toggle('hidden',i!==n));document.getElementById('final').classList.add('hidden');document.getElementById('bar').style.width=(n-1)*33.33+'%';}
function answer(btn,correct){if(answered)return;if(correct){answered=true;btn.classList.add('correct');document.getElementById('answerNote').textContent='That’s right. A home is special because of the love you fill it with. ❤️';document.getElementById('next2').disabled=false;document.getElementById('bar').style.width='66.66%';celebrate()}else{btn.classList.add('wrong');document.getElementById('answerNote').textContent='Try once more, Mummy. Think of what matters most. ♡';setTimeout(()=>btn.classList.remove('wrong'),650)}}
function revealGift(){document.getElementById('stage3').classList.add('hidden');document.getElementById('final').classList.remove('hidden');document.getElementById('bar').style.width='100%';celebrate()}
function celebrate(){const symbols=['✦','♡','✨','💛','✧'];for(let i=0;i<18;i++){const s=document.createElement('span');s.className='spark';s.textContent=symbols[Math.floor(Math.random()*symbols.length)];s.style.left=(8+Math.random()*84)+'vw';s.style.top=(45+Math.random()*40)+'vh';document.body.appendChild(s);setTimeout(()=>s.remove(),1900)}}
</script>
</body>
</html>
