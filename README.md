<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Sim ou Não</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
* { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color: transparent; }

:root {
  --pink: #ff6b9d;
  --pink2: #ff8fab;
  --purple: #c77dff;
  --yellow: #ffd93d;
  --bg1: #fff0f5;
  --bg2: #ffe4f0;
}

body {
  font-family: 'Nunito', sans-serif;
  background: linear-gradient(135deg, var(--bg1) 0%, var(--bg2) 50%, #f0e4ff 100%);
  min-height: 100dvh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  position: relative;
  touch-action: none;
}

.hearts-bg {
  position: fixed; inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}
.heart-float {
  position: absolute;
  font-size: 20px;
  opacity: 0.12;
  animation: floatup linear infinite;
  bottom: -30px;
}
@keyframes floatup {
  0%   { transform: translateY(0) rotate(0deg) scale(1); opacity:0.12; }
  50%  { opacity: 0.18; }
  100% { transform: translateY(-110vh) rotate(20deg) scale(0.7); opacity:0; }
}

.card {
  position: relative;
  z-index: 10;
  background: white;
  border-radius: 32px;
  padding: 36px 28px 32px;
  width: min(360px, 92vw);
  text-align: center;
  box-shadow:
    0 4px 20px rgba(255,107,157,0.15),
    0 20px 60px rgba(199,125,255,0.12);
  border: 1.5px solid rgba(255,107,157,0.15);
  animation: cardin 0.6s cubic-bezier(0.34,1.56,0.64,1);
}
@keyframes cardin {
  from { transform: scale(0.7) translateY(30px); opacity:0; }
  to   { transform: scale(1) translateY(0); opacity:1; }
}

.top-emoji {
  font-size: 64px;
  display: block;
  margin-bottom: 8px;
  animation: bounce 1.8s ease-in-out infinite;
}
@keyframes bounce {
  0%,100% { transform: translateY(0); }
  50%      { transform: translateY(-10px); }
}

.question {
  font-size: clamp(22px, 6.5vw, 30px);
  font-weight: 900;
  color: #e63476;
  line-height: 1.25;
  margin-bottom: 6px;
  letter-spacing: -0.3px;
}

.sub {
  font-size: clamp(13px, 3.5vw, 15px);
  color: #c99;
  margin-bottom: 32px;
  font-weight: 600;
}

.btn-row {
  display: flex;
  gap: 14px;
  justify-content: center;
  position: relative;
  height: 58px;
  align-items: center;
}

.btn-yes {
  font-family: 'Nunito', sans-serif;
  font-weight: 900;
  font-size: clamp(16px, 4.5vw, 20px);
  background: linear-gradient(135deg, #ff6b9d, #ff4d8d);
  color: white;
  border: none;
  border-radius: 50px;
  padding: 14px 36px;
  cursor: pointer;
  box-shadow: 0 4px 18px rgba(255,77,141,0.4);
  transition: transform 0.15s, box-shadow 0.15s;
  letter-spacing: 0.3px;
  flex-shrink: 0;
}
.btn-yes:active { transform: scale(0.95); box-shadow: 0 2px 8px rgba(255,77,141,0.3); }

.btn-no {
  font-family: 'Nunito', sans-serif;
  font-weight: 800;
  font-size: clamp(13px, 3.8vw, 16px);
  background: #f5f5f5;
  color: #bbb;
  border: 2px solid #eee;
  border-radius: 50px;
  padding: 11px 24px;
  cursor: pointer;
  position: absolute;
  right: 0;
  transition: font-size 0.3s, left 0.18s cubic-bezier(0.34,1.4,0.64,1), top 0.18s cubic-bezier(0.34,1.4,0.64,1);
  white-space: nowrap;
  flex-shrink: 0;
  touch-action: none;
  user-select: none;
  -webkit-user-select: none;
}

.hint {
  margin-top: 22px;
  font-size: clamp(11px, 3vw, 13px);
  color: #dbb;
  font-weight: 600;
  min-height: 20px;
  transition: all 0.3s;
}

/* === YES SCREEN === */
#yesScreen {
  display: none;
  position: fixed; inset: 0;
  background: linear-gradient(135deg, #ff6b9d, #c77dff);
  z-index: 100;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 24px;
  animation: popin 0.4s cubic-bezier(0.34,1.56,0.64,1);
}
@keyframes popin { from{transform:scale(0);opacity:0} to{transform:scale(1);opacity:1} }

.yes-emoji { font-size: 80px; animation: spin 0.6s ease; }
@keyframes spin { from{transform:rotate(-30deg)scale(0.5)} to{transform:rotate(0)scale(1)} }

.yes-title {
  font-size: clamp(30px, 9vw, 48px);
  font-weight: 900;
  color: white;
  margin: 16px 0 8px;
  text-shadow: 0 2px 12px rgba(0,0,0,0.15);
}
.yes-sub {
  font-size: clamp(15px, 4vw, 18px);
  color: rgba(255,255,255,0.85);
  font-weight: 600;
  max-width: 300px;
}

.btn-retry {
  font-family: 'Nunito', sans-serif;
  font-weight: 800;
  font-size: clamp(13px, 3.5vw, 16px);
  background: rgba(255,255,255,0.2);
  color: white;
  border: 2px solid rgba(255,255,255,0.5);
  border-radius: 50px;
  padding: 12px 28px;
  cursor: pointer;
  margin-top: 32px;
  backdrop-filter: blur(6px);
  transition: background 0.2s, transform 0.15s;
  letter-spacing: 0.3px;
}
.btn-retry:hover  { background: rgba(255,255,255,0.32); }
.btn-retry:active { transform: scale(0.95); }

.confetti-piece {
  position: fixed;
  width: 10px; height: 10px;
  top: -15px;
  border-radius: 2px;
  animation: confettifall linear forwards;
  z-index: 200;
}
@keyframes confettifall {
  0%   { transform: translateY(0) rotate(0deg); opacity:1; }
  100% { transform: translateY(105vh) rotate(720deg); opacity:0.2; }
}
</style>
</head>
<body>

<div class="hearts-bg" id="heartsBg"></div>

<div class="card" id="mainCard">
  <span class="top-emoji">🥺</span>
  <div class="question">Vamos transar<br>hoje? 💕</div>
  <div class="sub">pensa bem antes de responder…</div>

  <div class="btn-row" id="btnRow">
    <button class="btn-yes" onclick="clickYes()">Sim 💖</button>
    <button class="btn-no" id="btnNo"
      ontouchstart="runAway(event)"
      onmouseenter="runAway(event)">Não 🙅‍♀️</button>
  </div>

  <div class="hint" id="hint"></div>
</div>

<div id="yesScreen">
  <div class="yes-emoji">🎉</div>
  <div class="yes-title">VAI ME DAR SIM 😈</div>
  <div class="yes-sub">Eu sabia que tu não ia aguentar KKKKKK ❤️‍🔥<br><br>Hoje tu vai entrar na vara 😈</div>
  <button class="btn-retry" onclick="resetGame()">🔄 Quer tentar de novo?</button>
</div>

<script>
// ─── FLOATING HEARTS BG ───
const heartsBg = document.getElementById('heartsBg');
const emojis = ['💕','💗','💓','💖','✨','🌸','💝','💞'];
for (let i = 0; i < 18; i++) {
  const h = document.createElement('div');
  h.className = 'heart-float';
  h.textContent = emojis[i % emojis.length];
  h.style.left = (Math.random() * 100) + 'vw';
  h.style.animationDuration = (5 + Math.random() * 8) + 's';
  h.style.animationDelay = (Math.random() * 8) + 's';
  h.style.fontSize = (14 + Math.random() * 16) + 'px';
  heartsBg.appendChild(h);
}

// ─── NO BUTTON ESCAPE ───
const btnNo = document.getElementById('btnNo');
const hint  = document.getElementById('hint');
let attempts = 0;

const hints = [
  '', '', '',
  'Quase… 😏',
  'Não é essa direção 😂',
  'Tenta mais um pouco!',
  'Psiu… o sim tá bem ali 👀',
  'Parece que o não não quer ser clicado 🤭',
  'O botão é vivo, simbora não! 😹',
  'Desiste e clica no sim logo! 💅',
  'Juro que o não fugiu de verdade 😂',
  '…ou clica no SIM, vai!',
];

function runAway(e) {
  e.preventDefault();
  attempts++;

  if (attempts > 5)  btnNo.style.fontSize = '12px';
  if (attempts > 9)  btnNo.style.fontSize = '10px';
  if (attempts > 13) btnNo.style.fontSize = '8px';

  const vw = window.innerWidth;
  const vh = window.innerHeight;
  const bw = btnNo.offsetWidth;
  const bh = btnNo.offsetHeight;

  const x = Math.random() * (vw - bw - 16) + 8;
  const y = Math.random() * (vh - bh - 16) + 8;

  btnNo.style.position = 'fixed';
  btnNo.style.right    = 'auto';
  btnNo.style.left     = x + 'px';
  btnNo.style.top      = y + 'px';
  btnNo.style.zIndex   = 50;

  hint.textContent = attempts < hints.length ? (hints[attempts] || '') : 'Força! 😂';

  if (attempts >= 5) {
    const yesBtn = document.querySelector('.btn-yes');
    const scale  = Math.min(1 + attempts * 0.03, 1.5);
    yesBtn.style.transform  = `scale(${scale})`;
    yesBtn.style.boxShadow  = `0 4px ${18 + attempts * 2}px rgba(255,77,141,${Math.min(0.4 + attempts*0.02, 0.8)})`;
  }
}

// ─── YES ───
function clickYes() {
  document.getElementById('yesScreen').style.display = 'flex';
  launchConfetti();
}

// ─── RESET ───
function resetGame() {
  document.getElementById('yesScreen').style.display = 'none';

  attempts         = 0;
  hint.textContent = '';

  btnNo.style.position   = 'absolute';
  btnNo.style.left       = 'auto';
  btnNo.style.top        = 'auto';
  btnNo.style.right      = '0';
  btnNo.style.fontSize   = '';
  btnNo.style.zIndex     = '';
  btnNo.style.transition = '';

  const yesBtn = document.querySelector('.btn-yes');
  yesBtn.style.transform = '';
  yesBtn.style.boxShadow = '';
}

// ─── CONFETTI ───
function launchConfetti() {
  const colors = ['#ff6b9d','#c77dff','#ffd93d','#ff4d8d','#a8ff78','#78cfff','#ffb347'];
  for (let i = 0; i < 80; i++) {
    setTimeout(() => {
      const c = document.createElement('div');
      c.className = 'confetti-piece';
      c.style.left             = Math.random() * 100 + 'vw';
      c.style.background       = colors[Math.floor(Math.random() * colors.length)];
      c.style.width            = (6 + Math.random() * 8) + 'px';
      c.style.height           = (6 + Math.random() * 8) + 'px';
      c.style.borderRadius     = Math.random() > 0.5 ? '50%' : '2px';
      c.style.animationDuration = (2 + Math.random() * 2) + 's';
      c.style.animationDelay   = (Math.random() * 0.5) + 's';
      document.body.appendChild(c);
      setTimeout(() => c.remove(), 4000);
    }, i * 30);
  }
}
</script>
</body>
</html>
