<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cardiac Anomaly Report</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,700;1,600;1,700&family=Jost:wght@300;400;500;600&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root{
    --deep: #1a0b2e;
    --purple: #4a1256;
    --purple-glow: #7b2d8e;
    --red: #e8154b;
    --red-soft: #ff5470;
    --white: #ffffff;
    --mist: #d9c6e8;
  }

  *{ box-sizing: border-box; margin:0; padding:0; }

  html,body{
    min-height:100vh;
    background: radial-gradient(circle at 30% 20%, var(--purple-glow) 0%, var(--purple) 35%, var(--deep) 75%);
    font-family:'Jost', sans-serif;
    color: var(--white);
    overflow-x:hidden;
  }

  body{
    display:flex;
    align-items:center;
    justify-content:center;
    padding: 40px 20px;
    position:relative;
  }

  /* ambient pulse glow behind everything */
  .glow{
    position:fixed;
    top:50%; left:50%;
    width:140vmax; height:140vmax;
    transform:translate(-50%,-50%);
    background: radial-gradient(circle, rgba(232,21,75,0.18) 0%, transparent 55%);
    animation: pulseGlow 1.35s ease-in-out infinite;
    pointer-events:none;
    z-index:0;
  }
  @keyframes pulseGlow{
    0%,100%{ opacity:.5; transform:translate(-50%,-50%) scale(1); }
    45%{ opacity:1; transform:translate(-50%,-50%) scale(1.06); }
  }

  .card{
    position:relative;
    z-index:1;
    width:100%;
    max-width:720px;
    background: rgba(26,11,46,0.55);
    border: 1px solid rgba(217,198,232,0.25);
    border-radius: 18px;
    padding: 48px 40px 40px;
    backdrop-filter: blur(14px);
    box-shadow: 0 30px 80px rgba(0,0,0,0.45), 0 0 0 1px rgba(255,255,255,0.03) inset;
  }

  .eyebrow{
    display:flex;
    align-items:center;
    justify-content:space-between;
    font-family:'Space Mono', monospace;
    font-size: 11px;
    letter-spacing: 3px;
    color: var(--mist);
    text-transform:uppercase;
    margin-bottom: 22px;
  }
  .eyebrow .dot{
    display:inline-block;
    width:7px; height:7px;
    border-radius:50%;
    background: var(--red);
    margin-right:8px;
    box-shadow: 0 0 8px var(--red);
    animation: blink 1.35s ease-in-out infinite;
  }
  @keyframes blink{ 0%,100%{opacity:1;} 50%{opacity:.25;} }

  /* ECG line */
  .ecg-wrap{
    width:100%;
    height:90px;
    margin: 6px 0 18px;
    overflow:hidden;
    border-top: 1px solid rgba(217,198,232,0.18);
    border-bottom: 1px solid rgba(217,198,232,0.18);
  }
  .ecg-wrap svg{ width:200%; height:100%; display:block; }
  .ecg-line{
    fill:none;
    stroke: var(--red-soft);
    stroke-width:2.5;
    stroke-linecap:round;
    stroke-linejoin:round;
    filter: drop-shadow(0 0 6px rgba(255,84,112,0.7));
    animation: scroll 4s linear infinite;
  }
  @keyframes scroll{
    from{ transform:translateX(0); }
    to{ transform:translateX(-50%); }
  }

  .bpm-row{
    display:flex;
    align-items:baseline;
    gap:10px;
    font-family:'Space Mono', monospace;
    color: var(--mist);
    font-size:12px;
    letter-spacing:1px;
    margin-bottom: 28px;
  }
  .bpm-number{
    font-size:26px;
    color: var(--red-soft);
    font-weight:700;
  }

  h1{
    font-family:'Playfair Display', serif;
    font-weight:600;
    font-style:italic;
    font-size: clamp(28px, 5.2vw, 42px);
    line-height:1.3;
    color: var(--white);
    margin-bottom: 8px;
  }
  h1 .accent{
    font-style:italic;
    font-weight:700;
    color: var(--red-soft);
    background: linear-gradient(180deg, transparent 60%, rgba(232,21,75,0.35) 60%);
  }

  .sub{
    font-size:15px;
    color: var(--mist);
    line-height:1.7;
    max-width: 54ch;
    margin: 18px 0 30px;
  }

  .divider{
    height:1px;
    background: linear-gradient(90deg, transparent, rgba(217,198,232,0.35), transparent);
    margin: 28px 0;
  }

  .to-row{
    display:flex;
    align-items:center;
    gap:10px;
    font-family:'Space Mono', monospace;
    font-size:13px;
    color: var(--mist);
    flex-wrap:wrap;
    margin-bottom:30px;
  }
  .to-row input{
    background: transparent;
    border:none;
    border-bottom: 1px dashed rgba(217,198,232,0.5);
    color: var(--white);
    font-family:'Playfair Display', serif;
    font-style:italic;
    font-size:17px;
    padding: 2px 4px;
    min-width: 160px;
    outline:none;
  }
  .to-row input::placeholder{ color: rgba(217,198,232,0.55); }
  .to-row input:focus{ border-bottom-color: var(--red-soft); }

  .actions{
    display:flex;
    align-items:center;
    gap:18px;
    flex-wrap:wrap;
  }

  button.confess{
    background: linear-gradient(135deg, var(--red) 0%, #a6114f 100%);
    color: var(--white);
    border:none;
    padding: 14px 26px;
    border-radius: 999px;
    font-family:'Jost', sans-serif;
    font-weight:600;
    font-size:14px;
    letter-spacing:0.5px;
    cursor:pointer;
    box-shadow: 0 10px 30px rgba(232,21,75,0.4);
    transition: transform .2s ease, box-shadow .2s ease;
  }
  button.confess:hover{
    transform: translateY(-2px) scale(1.02);
    box-shadow: 0 14px 36px rgba(232,21,75,0.55);
  }
  button.confess:active{ transform: translateY(0) scale(0.98); }

  .status{
    font-family:'Space Mono', monospace;
    font-size:12px;
    color: var(--mist);
    opacity:0;
    transition: opacity .4s ease;
  }
  .status.show{ opacity:1; }

  .hearts{
    position:fixed;
    inset:0;
    pointer-events:none;
    z-index:5;
    overflow:hidden;
  }
  .heart-particle{
    position:absolute;
    bottom:-40px;
    font-size: 20px;
    opacity:0.9;
    animation: rise 3.2s ease-in forwards;
  }
  @keyframes rise{
    0%{ transform: translateY(0) translateX(0) rotate(0deg); opacity:0.95; }
    10%{ opacity:1; }
    100%{ transform: translateY(-100vh) translateX(var(--drift, 40px)) rotate(20deg); opacity:0; }
  }

  @media (max-width:480px){
    .card{ padding:34px 22px 28px; }
  }

  @media (prefers-reduced-motion: reduce){
    .ecg-line, .glow, .eyebrow .dot, .heart-particle{ animation: none !important; }
  }
</style>
</head>
<body>

<div class="glow"></div>

<div class="card">
  <div class="eyebrow">
    <span><span class="dot"></span>Cardiac Anomaly Report</span>
    <span id="clock"></span>
  </div>

  <div class="ecg-wrap">
    <svg viewBox="0 0 600 90" preserveAspectRatio="none">
      <path class="ecg-line" d="
        M0,45 L40,45 L55,45 L62,20 L70,70 L78,10 L86,45 L100,45
        L140,45 L155,45 L162,20 L170,70 L178,10 L186,45 L200,45
        L240,45 L255,45 L262,20 L270,70 L278,10 L286,45 L300,45
        L340,45 L355,45 L362,20 L370,70 L378,10 L386,45 L400,45
        L440,45 L455,45 L462,20 L470,70 L478,10 L486,45 L500,45
        L540,45 L555,45 L562,20 L570,70 L578,10 L586,45 L600,45
      " transform="translate(0,0)"/>
      <path class="ecg-line" d="
        M0,45 L40,45 L55,45 L62,20 L70,70 L78,10 L86,45 L100,45
        L140,45 L155,45 L162,20 L170,70 L178,10 L186,45 L200,45
        L240,45 L255,45 L262,20 L270,70 L278,10 L286,45 L300,45
        L340,45 L355,45 L362,20 L370,70 L378,10 L386,45 L400,45
        L440,45 L455,45 L462,20 L470,70 L478,10 L486,45 L500,45
        L540,45 L555,45 L562,20 L570,70 L578,10 L586,45 L600,45
      " transform="translate(600,0)"/>
    </svg>
  </div>

  <div class="bpm-row">
    <span>RESTING HEART RATE:</span>
    <span class="bpm-number" id="bpm">72</span>
    <span>BPM &nbsp;→&nbsp; MEASURED IN YOUR PRESENCE:</span>
    <span class="bpm-number" id="bpm2">142</span>
    <span>BPM</span>
  </div>

  <h1>You literally trigger my<br><span class="accent">fight-or-flight response</span> —<br>but in the best way possible.</h1>

  <p class="sub">
    I've run the tests. Every time you're near, my pulse spikes, my palms go
    traitor, and my brain forgets every sentence it had queued up. Textbook
    adrenaline response. The only unusual finding is that I keep walking
    toward the thing that's supposed to make me run.
  </p>

  <div class="divider"></div>

  <div class="to-row">
    <span>TO:</span>
    <input type="text" id="nameInput" placeholder="type his name here">
    <span>— consider this my official confession.</span>
  </div>

  <div class="actions">
    <button class="confess" id="confessBtn">I mean every word 💜</button>
    <span class="status" id="status">felt, logged, and permanently on record.</span>
  </div>
</div>

<div class="hearts" id="hearts"></div>

<script>
  // live clock in the eyebrow, medical-report style
  const clockEl = document.getElementById('clock');
  function tick(){
    const d = new Date();
    clockEl.textContent = d.toLocaleTimeString([], {hour:'2-digit', minute:'2-digit', second:'2-digit'});
  }
  tick();
  setInterval(tick, 1000);

  // animate the BPM counters on load
  function animateCount(el, from, to, duration){
    const start = performance.now();
    function step(now){
      const p = Math.min((now - start) / duration, 1);
      const eased = 1 - Math.pow(1 - p, 3);
      el.textContent = Math.round(from + (to - from) * eased);
      if(p < 1) requestAnimationFrame(step);
    }
    requestAnimationFrame(step);
  }
  window.addEventListener('load', () => {
    animateCount(document.getElementById('bpm'), 60, 72, 900);
    animateCount(document.getElementById('bpm2'), 72, 142, 1600);
  });

  // heart burst on confession click
  const heartsWrap = document.getElementById('hearts');
  const btn = document.getElementById('confessBtn');
  const status = document.getElementById('status');
  const symbols = ['💜','❤️','🩷','💗'];

  btn.addEventListener('click', () => {
    for(let i=0;i<26;i++){
      const h = document.createElement('span');
      h.className = 'heart-particle';
      h.textContent = symbols[Math.floor(Math.random()*symbols.length)];
      h.style.left = Math.random()*100 + 'vw';
      h.style.setProperty('--drift', (Math.random()*160-80) + 'px');
      h.style.animationDelay = (Math.random()*0.6) + 's';
      h.style.fontSize = (16 + Math.random()*18) + 'px';
      heartsWrap.appendChild(h);
      setTimeout(() => h.remove(), 3800);
    }
    status.classList.add('show');
  });
</script>

</body>
</html>
